# Learn Workflow Development Kit

- **Workflow Development Kit (WDK)** turns async functions into durable workflows, handling queues, retry, and persistence behind the scenes with the **directives** `use workflow` and `use step`.
- This is useful for AI agents (or onboarding e-mails) that reason across long contexts and need to **pause for hours or days** between API calls **without consuming resources**. Without handrolling a custom solution. Allows devs to focus on logic, not infra. You write async code. WDK makes it durable, locally or on the cloud.

```tsx
export async function hailRide(requestId: string) {
  "use workflow";

  const request = await validateRideRequest(requestId);
  const trip = await assignDriver(request);
  const confirmation = await notifyRider(trip);
  const receipt = await createReceipt(trip);

  return receipt;
}

async function validateRideRequest(requestId: number) {
  "use step";
  
  const response = await fetch(`https://example.com/api/rides/${requestId}`);

  // ...
}

// ...
```

- Each step compiles into an isolated API route and automatically retries on failure
- The Workflow DevKit's `sleep` function suspends execution of a workflow for seconds, hours, days, or even months.

```tsx
import { sleep } from "workflow";

export async function offerLoyaltyReward(riderId: string) {
  "use workflow";
  
  // Wait 3 days before issuing a loyalty credit
  await sleep("3d"); // No resources used during sleep!!!

  return { riderId, reward: "Ride Credit" };
}
```


## Quickstart

```sh
pnpm dev

curl -X POST --json '{"email":"hello@example.com"}' http://localhost:3000/api/signup

npx workflow inspect runs --web
```

- Worlds automatically set up persistence and queues. Cloud agnostic, so the same code you test locally behaves identically when deployed to the cloud.
- 

