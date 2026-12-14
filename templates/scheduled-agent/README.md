# Scheduled-agent starter

This is a runnable local validation/test fixture, not proof of live generation.
Native execution requires a selected subscription-authenticated
`restricted-generation` harness and approved permissions. No app-defined dollar
or token cap is required; provider usage limits apply. Never substitute an API
key, ordinary chat, unrestricted runner, or fabricated report on failure.

```sh
pnpm app create my-report --template scheduled-agent
pnpm app validate my-report
node --test apps/my-report/test/*.test.mjs
pnpm app build my-report
pnpm app install my-report
```

From the catalog root, these validate/test/build or print manual installation
instructions. They do not start agents, contact providers, approve grants, enable
schedules, or launch Radius. Review the generated identity and metadata.

The bundle has no JavaScript worker or view. Its `generate` action declares a
local prompt, `restricted-generation`, approved `previous-local-day` activity,
and an `html-artifact` result. The worker API cannot replace this descriptor with
an ad hoc agent loop. `activity` requests only conversation metadata fields
`title`, `createdAt`, and `updatedAt`; it does not request transcripts or pages.
`reports` allows owned artifact publication, not opening. No delivery permission
is requested by this starter.

For future native use, separately approve the requested requirements and create
an instance with a title and explicit IANA timezone. Select the signed-in agent
through `agentHarnessId` in native configuration. Then separately review any
schedule binding, including its input, timezone, local time, agent and delivery.
The `daily` trigger only suggests `09:00`; its manifest has no enabled state.
Installing the app does not create a schedule or instance. Radius must be running
for schedules. Reopening an existing artifact must not regenerate it.

Run original template tests with
`node --test templates/scheduled-agent/test/*.test.mjs`. These validate the bundle,
prompt and schemas only; no model is invoked and no report is generated. Native
authentication, isolation, scheduler, artifact and delivery tests belong to the host. No verified
screenshots exist, so `screenshots` stays empty. Version `0.1.1` includes the
[MIT license](bundle/LICENSE); retain the notice in generated apps. Source
publication does not enable generation, schedules or delivery, and no
signed/catalog release exists.
