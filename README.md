# Learn Workflow Development Kit

**Workflow Development Kit (WDK)** turns async functions into durable workflows, handling queues, retry, and persistence behind the scenes with `use workflow` and `use step`.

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

```tsx
import { sleep } from "workflow";

export async function offerLoyaltyReward(riderId: string) {
  "use workflow";
  
  // Wait 3 days before issuing a loyalty credit
  await sleep("3d"); // No resources used during sleep!!!

  return { riderId, reward: "Ride Credit" };
}
```
