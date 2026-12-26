# Build spec

> [EXAMPLE — REPLACE WITH YOUR PRODUCT]

## Scope carried forward

The first version records webhook deliveries, retries and response codes in one timeline. Uptime checks wait until customers ask for them.

## MVP scope

- A unique relay URL per endpoint that forwards each webhook to the developer's server.
- A timeline per endpoint showing each delivery, its retries and the response code.
- The request body and headers of each delivery, kept for the retention period.
- Sign-up, the free tier allowance and the paid plan.

## Non-goals

- Uptime checks.
- Team seats and shared workspaces.
- Alerting by chat or SMS.
- Replaying a delivery to the server.

## Acceptance criteria

- A webhook sent to the relay URL reaches the developer's server and appears in the timeline.
- A delivery whose server returns an error is shown as failed, with the response code.
- A provider retry appears under the same delivery.
- A free tier account that passes its allowance sees a clear upgrade prompt.

## Ship checklist

- Acceptance criteria pass on the deployed product.
- Sign-up, free tier limit and paid plan work with the payment provider in live mode.
- A contact address for problems is visible on the site.
