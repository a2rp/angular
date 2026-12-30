# Chapter 110 - Plan Angular Monorepos and Feature Boundaries

A monorepo stores multiple related applications and libraries in one version-control repository. It can make shared code and coordinated changes easier, but it does not remove the need for clear ownership. Microfrontends are a way to split a larger user experience into independently developed or deployed frontend parts. They are an architectural choice with operational costs, not a required next step for every Angular app.

## Why use a monorepo?

A monorepo can be useful when several applications share libraries, tools, and release practices. A single change can update a library and its consumers together. Consistent formatting, linting, and tests can be configured across projects.

Costs include larger repository size, more complex build configuration, access-control limits, and the need to keep project boundaries understandable. Use a workspace that matches the team's scale and tooling. Do not create many packages just because a framework supports them.

## Establish feature boundaries

Organize code around domain responsibilities, such as `billing`, `catalog`, and `accounts`, rather than a single global folder of unrelated components. Each feature should expose a deliberate public API and keep implementation details private.

Example workspace layout:

```text
workspace/
  projects/
    customer-portal/
    admin-console/
    shared-ui/
    catalog-data/
    auth-contracts/
```

The exact structure depends on the build system. The important part is that dependencies flow in a comprehensible direction. For example, apps may depend on domain libraries, while a low-level shared UI package should not import an application feature.

## Avoid circular dependencies

Suppose `catalog` imports from `orders`, and `orders` imports from `catalog`. This cycle makes code harder to test and change. Extract shared contracts or move the dependency to a higher-level composition point.

```text
Weak:
catalog <--> orders

Clearer:
catalog --> shared-contracts <-- orders
       \                         /
        --> application shell <--
```

The application shell can coordinate features through public APIs, route configuration, or explicit events. Avoid importing private source files from another library.

## Understand microfrontends

Microfrontends split an interface into independently managed parts. A host or shell may provide navigation and load remote features. Teams can then own a feature's delivery lifecycle, but the system must handle version compatibility, loading failures, shared dependencies, authentication, routing, and user experience consistency.

Use microfrontends when independent deployment and team ownership solve a real organizational or technical need. They may be a poor fit when one small team owns a single application and can deploy it as a unit. A modular monolith with well-defined Angular libraries often provides simpler development and operations.

## Define contracts between independently deployed parts

Contracts should describe what a feature needs and what it exposes. Keep them stable, versioned, and small. Avoid sharing mutable internal state across boundaries. Prefer explicit inputs, outputs, route contracts, and domain events.

Example framework-neutral event contract:

```ts
export interface CartItemAddedEvent {
  type: 'cart.item-added';
  productId: string;
  quantity: number;
}
```

Validate incoming messages at runtime when they cross a network or independently deployed boundary. TypeScript types alone do not validate data received from another runtime.

## Plan deployment and failure behavior

If a remote feature is unavailable, the host should show a useful fallback rather than a blank screen. Decide how authentication is shared, how asset URLs are versioned, and what happens when the host and a remote are deployed at different times.

Keep static assets and dependencies cacheable where safe, but do not let an old cached shell load an incompatible remote indefinitely. Use compatibility checks, controlled rollouts, and rollback paths.

## Keep builds efficient

As workspaces grow, run only the tasks needed for changed projects and their dependents. Cache deterministic build and test outputs when supported. Keep environment-specific secrets out of build artifacts and logs. A faster monorepo still needs reliable checks and clear ownership.

## Common mistakes

- Treating a monorepo as a substitute for boundaries.
- Letting every application import another application's internal files.
- Introducing microfrontends without independent deployment needs.
- Sharing mutable singleton state between separately deployed features.
- Relying on compile-time types to validate runtime messages.
- Forgetting the user experience when a remote feature fails to load.

## Quick review

1. What is a monorepo?
2. Why are library public APIs useful?
3. When might microfrontends be justified?
4. How can teams avoid a circular feature dependency?
5. Why should runtime messages be validated?

### Answers

1. A repository that contains multiple related projects, such as applications and libraries.
2. They hide implementation details and provide a stable boundary for consumers.
3. When independent team ownership and deployment meaningfully solve the system's needs.
4. Extract a shared contract or coordinate the features through a higher-level shell instead of making them import each other.
5. A TypeScript type is removed at runtime and cannot prove that external data has the expected shape.

## Exercises with solutions

### Exercise 1: Select an architecture

One team builds one customer portal and deploys it monthly. Should it start with a microfrontend platform?

**Solution:** Probably not. A modular Angular application with clear feature libraries is simpler. Revisit independent deployment only if team ownership or release needs change.

### Exercise 2: Repair a dependency cycle

The `orders` library imports a product type from `catalog`, while `catalog` imports an order service. Suggest a repair.

**Solution:** Move shared data contracts into a small `domain-contracts` library. Keep data access in a service owned by one domain or compose the domains in the application shell so the libraries no longer depend on each other.

### Exercise 3: Plan for a remote failure

A remote checkout feature fails to download. What should the host do?

**Solution:** Show a clear error or retry state, retain safe user input when possible, log a useful diagnostic without exposing secrets, and keep unrelated parts of the shell usable.

## Coding challenge with solution

### Challenge: Validate a feature event

Implement a small runtime type guard for a `cart.item-added` event and reject invalid quantities.

### Solution

```ts
interface CartItemAddedEvent {
  type: 'cart.item-added';
  productId: string;
  quantity: number;
}

function isCartItemAddedEvent(value: unknown): value is CartItemAddedEvent {
  if (typeof value !== 'object' || value === null) return false;

  const candidate = value as Record<string, unknown>;
  return candidate.type === 'cart.item-added'
    && typeof candidate.productId === 'string'
    && candidate.productId.length > 0
    && typeof candidate.quantity === 'number'
    && Number.isInteger(candidate.quantity)
    && candidate.quantity > 0;
}

const message: unknown = {
  type: 'cart.item-added',
  productId: 'book-42',
  quantity: 2
};

if (isCartItemAddedEvent(message)) {
  console.log(`${message.quantity} item(s) added for ${message.productId}`);
}
```

This guard validates the fields needed by the receiver. A real message bus should also handle malformed events, unknown event versions, and logging without leaking personal data.

## Further reading

- [Official documentation](https://angular.dev/overview) - consult the primary documentation for this chapter topic and current details.
