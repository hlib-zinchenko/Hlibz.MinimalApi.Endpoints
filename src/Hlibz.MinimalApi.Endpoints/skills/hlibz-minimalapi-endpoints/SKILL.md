---
name: hlibz-minimalapi-endpoints
description: Write minimal API endpoints as classes with Hlibz.MinimalApi.Endpoints (IEndpoint, IEndpointGroup, MapEndpoints). Use when adding, moving or changing an HTTP endpoint or a route group, its authorization, documented responses or request validation, setting an app-wide endpoint rule, or fixing an HMAE001 to HMAE011 build error.
---

# Hlibz.MinimalApi.Endpoints

One class per endpoint, mapped into the group it names. `Map` is an ordinary minimal API chain.

```csharp
using Hlibz.MinimalApi.Endpoints;
using Microsoft.AspNetCore.Http.HttpResults;
using Microsoft.AspNetCore.Mvc;

internal sealed class OrdersEndpointGroup : IEndpointGroup
{
    public string Prefix => "api/orders";

    public void Configure(RouteGroupBuilder group) => group.WithTags("Orders").RequireAuthorization();
}

/// <summary>Gets one order.</summary>
internal sealed class GetOrderEndpoint : IEndpoint<OrdersEndpointGroup>
{
    public RouteHandlerBuilder Map(IEndpointRouteBuilder group) =>
        group.MapGet("{id:int}", Handle)
            .ProducesErrors(StatusCodes.Status404NotFound);

    private static async Task<Results<Ok<OrderDto>, NotFound>> Handle(
        int id,
        [FromServices] IOrderService orders,
        CancellationToken cancellationToken) =>
        await orders.FindAsync(id, cancellationToken) is { } order
            ? TypedResults.Ok(order)
            : TypedResults.NotFound();
}
```

## Adding an endpoint

1. **Find its group**: a class implementing `IEndpointGroup` with the right `Prefix`. Authorization,
   tags and rate limits for the whole group go in its `Configure`, not on each endpoint.
2. **Write the class**, named `<Operation>Endpoint`: the name without `Endpoint` is the route name and
   the operation id clients generate code from, so renaming a released class changes their code. Two
   endpoints with one name stop the app from starting; set `Name` on one.
3. **Take services as handler parameters.** One instance serves every request: a constructor with
   parameters fails the build, and a field is shared between requests.
4. **Return a type that says what it sends**: `Ok<T>`, `Results<Ok<T>, NotFound>`, or a Hlibz.Results
   result where the app uses them.
5. **Write the `<summary>` for the API's users.** It is published as the operation's description; put
   notes for maintainers in `<remarks>`.
6. **Check its project is in `MapEndpoints(...)`.** An endpoint in an assembly that isn't passed is
   never mapped: a 404, with no warning.

## Documented responses

| Response | Comes from |
|---|---|
| Success | The handler's return type. A bare `IResult` documents none: add `.Produces<T>()`, or `.ProducesFile(contentType)` for a download |
| `401`, `403`, `429` | Added for you when the endpoint ends up needing a user or rate limited: don't list them |
| Other errors | `.ProducesErrors(404, 409)`, which only documents; the handler still has to send them |
| Errors of a `Result<T, TError>` | Its error set, through `WithResultResponses()`: no `ProducesErrors` for them |

An upload takes `.AcceptsUpload(maxBytes)`. It also turns antiforgery off, so an app that signs users
in with cookies must protect that endpoint itself.

## With Hlibz.Results

Handlers return a `Result` only if `MapEndpoints` converts it for every endpoint. Check that this is
there before returning one:

```csharp
app.MapEndpoints(typeof(Program).Assembly, options => options
    .UseErrorResponse<ErrorResponse>()
    .ConfigureEndpoints(endpoint => endpoint.Builder.WithResultResponses()));
```

Without it every failure is sent as **200 OK**, and the build can't tell (HRES008 doesn't see into
endpoint classes). Test one failing request.

## Validating requests

With `options.AddFluentValidation()`, any handler parameter that has a registered `IValidator<T>` is
validated before the handler runs. **An `internal` validator isn't registered** by FluentValidation's
assembly scan unless it is told to, and then invalid requests go through:

```csharp
builder.Services.AddValidatorsFromAssemblyContaining<Program>(includeInternalTypes: true);
```

Check how the app validates before adding a rule: FluentValidation, `AddValidation()` with
DataAnnotations, or its use cases. Using two on one type answers failures in two shapes.

## Rules for the whole app

Put a rule for every endpoint, or every group of a kind, in `MapEndpoints`' options rather than on each
class: `ConfigureEndpoints(...)`, or `ConfigureGroups<IAdminEndpointGroup>(...)` for groups sharing an
interface. They run after each group's `Configure` and each endpoint's `Map`, and may throw to stop
startup when an endpoint breaks the rule.

Options and discovery: https://github.com/hlib-zinchenko/Hlibz.MinimalApi.Endpoints
