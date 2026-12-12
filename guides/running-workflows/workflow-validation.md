---
description: Check workflow definitions before publication, validate start requests, and check activity inputs after Elsa evaluates expressions.
---

# Workflow Validation

A workflow can declare an `OrderId` input and still receive an empty string when it starts.
An activity later in the workflow might calculate a quantity from a previous step.
Check each rule when the data it needs is available.

| What do you need to check? | Where to check it |
| --- | --- |
| Does the definition declare `OrderId`? | Handle `WorkflowDefinitionValidating` or call `IWorkflowValidator.ValidateAsync` explicitly. |
| Did the caller supply a usable order ID? | Validate the request before starting or dispatching. Use `WorkflowExecuting` inside the runner. |
| Is the calculated quantity positive? | Override `CanExecute` or `CanExecuteAsync` on the activity. |

These examples target Elsa 3.8.4, 3.10.2 and 3.10.3. They assume .NET implicit usings
and a workflow with the definition ID
`process-order`. Replace it with your own [definition ID](workflow-definition-lifecycle.md).
The handlers apply to every version of that definition.

## Check the definition before publication

With workflow management enabled, Elsa's publisher calls `IWorkflowValidator` on the
materialized workflow. By default, validation errors block publication
(`ManagementOptions.FailOnValidationErrors` is `true`). Saving a draft and publishing it
are separate operations.

To add a rule, handle `WorkflowDefinitionValidating` and append errors to the shared
collection. This lets the caller see your errors alongside built-in checks such as
duplicate input names.

```csharp
using Elsa.Mediator.Contracts;
using Elsa.Workflows.Management.Notifications;

public sealed class CheckOrderDefinition
    : INotificationHandler<WorkflowDefinitionValidating>
{
    public Task HandleAsync(
        WorkflowDefinitionValidating notification,
        CancellationToken cancellationToken)
    {
        var workflow = notification.Workflow;

        if (workflow.Identity.DefinitionId == "process-order" &&
            !workflow.Inputs.Any(x => x.Name == "OrderId" && x.Type == typeof(string)))
        {
            notification.ValidationErrors.Add(
                new("Declare OrderId as a string input."));
        }

        return Task.CompletedTask;
    }
}
```

If your application runs a workflow directly, call the validator yourself when you
need the same checks. The runner does not repeat publication validation automatically.
Here, `validator` is an injected `Elsa.Workflows.Management.IWorkflowValidator`,
`runner` is an `IWorkflowRunner`, and `workflow` is the materialized
`Elsa.Workflows.Activities.Workflow` you intend to run. For a stored definition, call
`IWorkflowDefinitionService.MaterializeWorkflowAsync` and use the returned graph's
`Workflow` property. Pass the caller's inputs in `options` (`RunWorkflowOptions`).

```csharp
var errors = (await validator.ValidateAsync(workflow, cancellationToken)).ToList();
if (errors.Count > 0)
{
    throw new System.ComponentModel.DataAnnotations.ValidationException(
        string.Join(Environment.NewLine, errors.Select(x => x.Message)));
}

await runner.RunAsync(workflow, options, cancellationToken);
```

## Check the values supplied at startup

If you control the calling API, validate the request before calling Elsa. This lets
you return field-level errors before creating an instance or queuing work. For a
dispatched workflow, an exception in the worker comes too late to reject the
original request.

To enforce a rule across starts that go through the workflow runner, handle
`WorkflowExecuting`. The runner sends this notification at the beginning of each
execution cycle, including resumes. Check for `Pending` so a bookmark resume
doesn't have to supply the original order ID again.

```csharp
using System.ComponentModel.DataAnnotations;
using Elsa.Mediator.Contracts;
using Elsa.Workflows;
using Elsa.Workflows.Notifications;

public sealed class CheckOrderStart : INotificationHandler<WorkflowExecuting>
{
    public Task HandleAsync(
        WorkflowExecuting notification,
        CancellationToken cancellationToken)
    {
        var context = notification.WorkflowExecutionContext;

        if (notification.Workflow.Identity.DefinitionId != "process-order" ||
            context.SubStatus != WorkflowSubStatus.Pending)
        {
            return Task.CompletedTask;
        }

        if (!context.Input.TryGetValue("OrderId", out var value) ||
            value is not string orderId || string.IsNullOrWhiteSpace(orderId))
        {
            throw new ValidationException("OrderId is required.");
        }

        return Task.CompletedTask;
    }
}
```

This example expects a .NET string. If your application passes JSON values, normalize
them at the API boundary or adapt the type check to the values your host supplies.

Register the definition handler in the host that validates or publishes definitions
and the start handler in each host that runs workflows. If one host does both,
register both handlers before building the service provider. Import
`Microsoft.Extensions.DependencyInjection` for `AddNotificationHandler`.

```csharp
services.AddNotificationHandler<CheckOrderDefinition>();
services.AddNotificationHandler<CheckOrderStart>();
```

With the default notification strategy, the runner awaits the handler before
`WorkflowStarted` and before any activity runs. An exception propagates to the
runner's caller. It does not go through activity incident handling. An instance
may already exist at this point.

## Check an activity's resolved inputs

In the default activity pipeline, Elsa sends `ActivityExecuting` **before** it
evaluates the activity's inputs. The invoker then evaluates inputs marked
`AutoEvaluate`, calls `CanExecuteAsync`, and invokes the activity if the check passes.
The default implementation of `CanExecuteAsync` calls `CanExecute`.

For a [custom activity](../../extensibility/custom-activities.md), read the resolved
value with `Get(context)`. Use the asynchronous override if the check needs I/O.

```csharp
using System.ComponentModel.DataAnnotations;
using Elsa.Extensions;
using Elsa.Workflows;
using Elsa.Workflows.Models;

public sealed class ReserveStock : CodeActivity
{
    public Input<int> Quantity { get; set; } = new(0);

    protected override bool CanExecute(ActivityExecutionContext context)
    {
        if (Quantity.Get(context) <= 0)
        {
            throw new ValidationException("Quantity must be positive.");
        }

        return true;
    }

    protected override void Execute(ActivityExecutionContext context)
    {
        // Reserve stock here.
    }
}
```

* **Throw** for invalid data that should fault the activity. The default exception
  middleware applies the configured [incident strategy](../../operate/incidents/strategies.md).
* **Return `false`** for an unmet precondition. Elsa leaves the activity pending.
  This neither completes the activity nor schedules a retry on its own.

For inputs with `AutoEvaluate = false`, validate the value where the activity
explicitly evaluates it.

### Apply a rule to activities you don't own

These versions have no built-in notification between automatic input evaluation
and `CanExecuteAsync`. If you need a shared check before the activity body runs,
subclass the invoker used by your host (`DefaultActivityInvokerMiddleware` or
`BackgroundActivityInvokerMiddleware`). Override `ExecuteActivityAsync`, validate
the resolved values, and call `base.ExecuteActivityAsync(context)` only on success.

Replace the existing invoker in the activity pipeline and preserve the other
middleware. By this point the precondition has passed and the activity is already
`Running`. Keep checks free of side effects because the invoker can also run on
resumption or during background execution. Avoid evaluating expressions a second
time in an `ActivityExecuting` handler.

## Related source

The Elsa 3.10.2 implementation shows where each check runs.

* [Workflow definition publisher](https://github.com/elsa-workflows/elsa-core/blob/76700bad5435ab08db5815866f5640101f6d1e25/core/src/modules/Elsa.Workflows.Management/Services/WorkflowDefinitionPublisher.cs)
* [Workflow runner](https://github.com/elsa-workflows/elsa-core/blob/76700bad5435ab08db5815866f5640101f6d1e25/core/src/modules/Elsa.Workflows.Core/Services/WorkflowRunner.cs)
* [Activity invoker](https://github.com/elsa-workflows/elsa-core/blob/76700bad5435ab08db5815866f5640101f6d1e25/core/src/modules/Elsa.Workflows.Core/Middleware/Activities/DefaultActivityInvokerMiddleware.cs)
