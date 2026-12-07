# Tally Workout for Hermes Agent

Connect Hermes Agent to Tally Workout, the free iPhone and Android strength-training log where you record each set at the gym, even offline. Your agent can read logged sets and planned workouts, and plan, move, skip, or change workouts on dates you pick in the app. With a Full access key, it can also log, change, or delete finished workouts, with 7 days to undo each change.

## Setup

1. Get the free Tally Workout mobile app and create an account at https://tallyworkout.app.
2. In the app, open Settings > API keys, create a key, and pick "Read and plan" (or "Full access" if you want the agent to log or fix finished workouts).
3. Save the key and install the plugin:

```bash
echo 'TALLY_API_KEY=tally_ct_...' >> ~/.hermes/.env
hermes plugins install tally-workout
hermes plugins enable tally-workout
```

4. Try a request such as: "Review my logged sets from the past two weeks and plan my next upper-body workout for Thursday."

## What to know

- **Hosted server, no local code:** This package is configuration only. Every tool call and its arguments go to https://mcp.tallyworkout.app/api/mcp with your API key as a bearer header, and your training data comes back from that server.
- **Approval before writes:** The plugin marks the server untrusted, so Hermes asks before every tool the server does not mark read-only.
- **Protected days:** Workouts you build or edit in the Tally Workout app are protected. Plan, move, and delete tools skip those days unless you ask.
- **Revoke any time:** API keys do not expire, and you can revoke any key at any time in the Tally Workout app under Settings > API keys.

## Links

- Full tool list (25 tools: 12 read, 13 write): https://tallyworkout.app/connect/mcp
- Support: support@tallyworkout.app
