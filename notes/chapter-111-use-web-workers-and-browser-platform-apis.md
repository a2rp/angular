# Chapter 111 - Use Web Workers and Browser APIs Safely

The browser provides APIs for tasks such as timers, storage, location, notifications, and background computation. Angular applications can use these APIs, but should isolate browser-specific behavior and consider server rendering, privacy, and support differences. A Web Worker can move CPU-heavy JavaScript away from the main thread so the page remains responsive.

## Keep the main thread responsive

The main thread handles page rendering and user interaction. Long synchronous work can make buttons feel delayed and cause scrolling to stutter. A worker runs in a separate execution context and communicates with the main page by messages.

Use a worker for substantial CPU-bound work, such as parsing a large local file or processing a large dataset. A worker is not automatically faster for a tiny task because messages and structured cloning have overhead. Workers also cannot directly manipulate the DOM.

## Generate and use an Angular worker

Angular CLI can create a worker scaffold for an application:

```bash
ng generate web-worker data-processor
```

The generated placement and imports depend on the project. A simplified worker file can receive a message and post a result:

```ts
/// <reference lib="webworker" />

addEventListener('message', ({ data }) => {
  const numbers = data as number[];
  const total = numbers.reduce((sum, value) => sum + value, 0);
  postMessage({ total, count: numbers.length });
});
```

Create the worker from browser code and handle the response:

```ts
const worker = new Worker(
  new URL('./data-processor.worker', import.meta.url),
  { type: 'module' }
);

worker.addEventListener('message', event => {
  this.result = event.data;
});

worker.addEventListener('error', () => {
  this.errorMessage = 'The background calculation could not finish.';
});

worker.postMessage([4, 7, 9]);
```

Use the project-generated pattern for the installed Angular builder. Do not assume every test environment or server-rendered process supports `Worker`.

## Define a message contract

Workers communicate through messages. Define message shapes, validate input, and avoid sending objects that are too large to clone. For complex data, transferable objects can reduce copying, but they change ownership of the transferred resource.

```ts
type WorkerRequest = {
  requestId: string;
  values: number[];
};

type WorkerResponse = {
  requestId: string;
  total?: number;
  error?: string;
};
```

Use request IDs when several computations may be in flight. The caller can match each response to its request and ignore stale results after the user changes a filter or leaves a screen.

## Use browser APIs behind an abstraction

Directly accessing `window`, `document`, `localStorage`, or `navigator` during server rendering can fail because those globals may not exist. Put browser-specific behavior behind a service and access it only in a browser context.

```ts
import { Injectable, PLATFORM_ID, inject } from '@angular/core';
import { isPlatformBrowser } from '@angular/common';

@Injectable({ providedIn: 'root' })
export class DraftStorageService {
  private readonly platformId = inject(PLATFORM_ID);

  save(key: string, value: string): boolean {
    if (!isPlatformBrowser(this.platformId)) return false;

    try {
      localStorage.setItem(key, value);
      return true;
    } catch {
      return false;
    }
  }
}
```

Storage can be blocked, full, or unavailable in private browsing modes. Treat storage as optional and handle errors. Never place passwords, access tokens, or sensitive personal data in a storage area without a carefully reviewed security design.

## Respect user permission and privacy

Some browser features require explicit user permission or a secure context. Ask only when the user initiates the feature and explain why it is needed. Handle denial as a normal outcome. Do not repeatedly prompt or assume that permission remains granted forever.

For location, notifications, camera, and similar APIs, design a fallback. For example, a user can enter a location manually if location access is denied. Avoid collecting more data than the feature needs.

## Clean up resources

Workers, event listeners, observers, and timers can keep consuming resources after a component is gone. Terminate a dedicated worker or remove listeners when their owner is destroyed. Use Angular lifecycle hooks or a destroy-aware subscription pattern for event streams.

```ts
worker.terminate();
```

The cleanup should match ownership. If a worker is shared by several features, do not terminate it while another feature still needs it.

## Common mistakes

- Moving a trivial calculation to a worker without measuring the overhead.
- Trying to access the DOM from a worker.
- Reading browser globals during server-side rendering.
- Assuming local storage always succeeds.
- Treating permission denial as an application crash.
- Ignoring worker errors or leaving workers running after use.

## Quick review

1. What problem can a Web Worker solve?
2. Can a worker directly update the page DOM?
3. Why should browser APIs be hidden behind a service?
4. What should happen when local storage or a permission is unavailable?

### Answers

1. It can run CPU-heavy work outside the main thread to keep the page responsive.
2. No. A worker communicates with the main thread through messages and cannot manipulate the DOM.
3. The service centralizes browser behavior, error handling, and platform checks, including support for server rendering.
4. The feature should fail gracefully and provide an alternate path where possible.

## Exercises with solutions

### Exercise 1: Decide whether to use a worker

An app adds two numbers when a button is clicked. Should this use a worker?

**Solution:** No. The computation is trivial, and worker startup and messaging cost more than performing the addition on the main thread.

### Exercise 2: Handle unavailable storage

What should a draft-saving service do if `localStorage.setItem` throws an exception?

**Solution:** Catch the error, report that local saving was unavailable, and keep the draft in application memory or offer another safe recovery path. Do not claim that the draft was saved.

### Exercise 3: Make the worker result current

A user submits two searches quickly and results can return in a different order. What should the message contract include?

**Solution:** Include a request ID or sequence number. Apply a response only if it matches the latest request the UI still cares about.

## Coding challenge with solution

### Challenge: Add request IDs to a worker calculation

Create a worker message contract and handler that sums numeric values, then demonstrate a caller matching the response by ID.

### Solution

```ts
interface SumRequest {
  id: number;
  values: number[];
}

interface SumResponse {
  id: number;
  total: number;
}
```

```ts
/// <reference lib="webworker" />

addEventListener('message', ({ data }: MessageEvent<SumRequest>) => {
  const request = data;
  if (!Array.isArray(request.values) || !request.values.every(Number.isFinite)) {
    return;
  }

  const response: SumResponse = {
    id: request.id,
    total: request.values.reduce((sum, value) => sum + value, 0)
  };

  postMessage(response);
});
```

```ts
let latestRequestId = 0;

function calculate(values: number[]): void {
  const id = ++latestRequestId;
  worker.postMessage({ id, values } satisfies SumRequest);
}

worker.addEventListener('message', ({ data }: MessageEvent<SumResponse>) => {
  if (data.id !== latestRequestId) return;
  this.total = data.total;
});
```

In a real component, create and terminate the worker using the component's lifecycle, and validate any data crossing a trust boundary at runtime.

## Further reading

- [Official documentation](https://angular.dev/overview) - consult the primary documentation for this chapter topic and current details.
