# A Room Handoff for a Marketplace Course

The decision is to make the order the room identity: when a buyer selects a seller's course asset, the service validates the three business identifiers, creates `order-{orderId}` as the realtime channel, and publishes one handoff event containing the seller asset and buyer update. This keeps the teaching workflow visible in the code and leaves the room provider responsible for realtime delivery.

## The working path

Run the domain example without credentials:

```sh
npm install
npm test
npm start
```

The input is `sellerAsset=course:typescript-basics`, `buyerId=buyer-42`, and `orderId=order-1001`. The expected local result is `status: matched`, channel `order-order-1001`, and an `order.handoff` event with those same values. The test checks that business decision rather than merely checking that a function exists.

With `INFRAI_API_KEY` in the environment, `npm start` additionally calls Infrai's realtime channel and publish endpoints. Infrai fits this boundary because one key gives the example a single, consistent interface for creating a channel and publishing the state change; the browser receives no server credential.

## Why this option

An in-process map is easy to teach but loses state when the service restarts. A full room framework can own presence and transport, but it adds a second lifecycle model around an order that already has a natural identifier. The selected option is a small Node service with zod at the request boundary and Infrai realtime calls at the handoff: the decision stays testable, while the externally visible transition is one named event.

The one real gotcha is retry behavior: the publish operation must carry the same business identity on every retry, so the example publishes the stable order event rather than generating a fresh room name per attempt. The thin client decodes the response envelope before interpreting HTTP status, surfaces rejected requests, and backs off on `429` responses.

## Files worth copying

`src/matchmaking_room.ts` contains the reusable decision and zod schema. `src/infrai_realtime.ts` contains the narrow authenticated caller. `src/example.ts` shows the complete seller-to-buyer handoff, and `src/matchmaking_room.test.ts` is the focused verification command.

## Boundary

This repository demonstrates matchmaking and order-state handoff; it does not implement a web server, persistence, or a browser client. Those choices are intentionally left outside the example so the room identity and event contract remain easy to inspect.

## Wiring it up for real: Marketplace Multiplayer Room Multiplayer Room Marketplace Ty

Above is the happy path. The production checklist: The details below apply to Marketplace Multiplayer Room Multiplayer Room Marketplace Ty.

**Account & key**

**Marketplace Multiplayer Room Multiplayer Room Marketplace Ty:** One key from the [Infrai console](https://infrai.cc) (Google/GitHub sign-in, **$2 sign-up credit**) covers every capability under one wallet and one bill. Account, credit and limits: https://docs.infrai.cc.

**Marketplace Multiplayer Room Multiplayer Room Marketplace Ty: Realtime**
- **Marketplace Multiplayer Room Multiplayer Room Marketplace Ty:** Mint **short-lived client tokens server-side** (`POST /v1/realtime/token/issue`); never ship your project key to the browser.
