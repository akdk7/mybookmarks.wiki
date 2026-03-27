# Guide: API Prompt Flow with Non-URL Dependencies

## Purpose

This guide documents a specific runtime pattern:

- the final link URL uses one placeholder
- an API-backed select should fill that final placeholder
- the API request itself depends on two earlier placeholders
- those dependency placeholders are not part of the final URL

Typical example:

```text
Final link URL:
https://domain.de/{{CHANGENBR}}

API request:
/changes/{{CHANGES_DATEMONTH}}/{{CHANGES_STAGE}}
```

Use this guide when you want the user to:

1. choose `CHANGES_DATEMONTH`
2. choose `CHANGES_STAGE`
3. load the possible `CHANGENBR` values from the API
4. choose one final change number
5. open the resolved URL

Related pages:

- [Dialog: Data Integrations](https://github.com/akdk7/mybookmarks/wiki/Dialog:-Data-Integrations)
- [Dialog: Integration Flows](https://github.com/akdk7/mybookmarks/wiki/Dialog:-Integration-Flows)
- [Dialog: Link Placeholder Prompt](https://github.com/akdk7/mybookmarks/wiki/Dialog:-Link-Placeholder-Prompt)
- [Guide: API Cascading Selects for Projects and Issues](https://github.com/akdk7/mybookmarks/wiki/Guide:-API-Cascading-Selects-for-Projects-and-Issues)
- [Guide: API Placeholder Sources and Actions](https://github.com/akdk7/mybookmarks/wiki/Guide:-API-Placeholder-Sources-and-Actions)

## The short model

![Screenshot: Runtime prompt driven by the flow](screenshots/dialog-link-placeholder-prompt.png)

The runtime chain is:

```text
CHANGES_DATEMONTH
+ CHANGES_STAGE
-> endpoint request
-> response mapping
-> placeholder source
-> CHANGENBR select
-> final URL
```

Important:

- the dependency placeholders do not need to appear in the final URL
- they still must exist as real link placeholders
- they must be part of Prompt Flow so the runtime dialog can collect them
- `Visible in Prompt` only controls visibility of included fields
- it does not, by itself, make a placeholder part of the runtime flow

## What makes this pattern different

In many simple setups, the runtime prompt only feels URL-driven:

```text
https://domain.de/{{PROJECT}}/{{ISSUE}}
```

In this guide, the dependency placeholders are only used for the API request:

```text
https://domain.de/{{CHANGENBR}}
```

but:

```text
/changes/{{CHANGES_DATEMONTH}}/{{CHANGES_STAGE}}
```

That means:

- `CHANGES_DATEMONTH` and `CHANGES_STAGE` are not final URL placeholders
- they are still required runtime inputs
- Prompt Flow is the clean way to make that dependency sequence explicit

## Exact recommended setup

Assume this target result:

```text
URL:
https://domain.de/{{CHANGENBR}}
```

### Placeholder 1: `CHANGES_DATEMONTH`

Recommended setup:

- type: `select`
- required: `true`
- prompt visible: `true`

This can be:

- a normal link placeholder with static options
- a placeholder based on a Placeholder Definition

Example options:

```text
2026-03
2026-04
```

### Placeholder 2: `CHANGES_STAGE`

Recommended setup:

- type: `select`
- required: `true`
- prompt visible: `true`

This can also be:

- a normal link placeholder with static options
- a placeholder based on a Placeholder Definition

Example options:

```text
P
Q
```

### Placeholder 3: `CHANGENBR`

Recommended setup:

- type: `select`
- required: `true`
- prompt visible: `true`

This is the placeholder that will receive the API-loaded options.

## Step 1: create the endpoint

Create an endpoint that uses the dependency placeholders in the request.

Example:

```text
Method: GET
Path: /changes/{{CHANGES_DATEMONTH}}/{{CHANGES_STAGE}}
```

Important:

- the placeholder names in the request must match the runtime placeholder names
- the request is resolved from the current prompt state

## Step 2: create the response mapping

For a dropdown, use:

```text
Mode: Options list
```

Typical mapping:

- collection path: `changes[*]`
- value path: `number`
- label path: `label`

Meaning:

- `value` is what gets stored into `CHANGENBR`
- `label` is what the user sees in the select

## Step 3: create the placeholder source

Recommended setup:

```text
Name: P-Changes
Placeholder name: CHANGENBR
Trigger: On dependency change
Depends on:
CHANGES_DATEMONTH
CHANGES_STAGE
```

Important:

- `Depends on` must use one placeholder name per line
- do not write both names in one comma-separated line
- the source will not load until both dependencies have values

### About the source placeholder name

The source has its own `Placeholder name` field.

Practical rule:

- keeping it equal to the real target placeholder is the least confusing setup
- but the actual runtime consumer is decided by the link binding

So this can still work:

```text
Source placeholder name: LINUX_P_CHANGES
Link binding target: CHANGENBR
```

Even then, the prompt flow step and the link binding should still refer to the real link placeholder:

```text
CHANGENBR
```

## Step 4: bind the source on the link

In the link editor, bind the source to the final select placeholder.

Result:

```text
CHANGENBR -> P-Changes
```

This is the important consumer-side attachment.

## Step 5: configure the link URL

The final link URL only needs the final placeholder:

```text
https://domain.de/{{CHANGENBR}}
```

That is valid even though the API request itself needs two more placeholders.

## Step 6: configure Prompt Flow

![Screenshot: Integration flow for non-URL dependencies](screenshots/dialog-integration-flows-steps.png)

Use a staged flow like this:

1. `Prompt step`
2. `API load step`
3. `Prompt step`
4. optional `Confirm` or direct execution

Exact example:

```text
Step 1: Prompt
Placeholders:
CHANGES_DATEMONTH
CHANGES_STAGE

Step 2: API load
Placeholders:
CHANGENBR

Step 3: Prompt
Placeholders:
CHANGENBR
```

Runtime result:

1. the user selects `CHANGES_DATEMONTH`
2. the user selects `CHANGES_STAGE`
3. the API load step resolves `/changes/{{CHANGES_DATEMONTH}}/{{CHANGES_STAGE}}`
4. `CHANGENBR` receives the loaded options
5. the user selects `CHANGENBR`
6. the final URL resolves to `https://domain.de/{{CHANGENBR}}`

## Placeholder Definitions are supported

The dependency placeholders may come from Placeholder Definitions instead of being authored fully on the link.

That means this setup is valid:

- `CHANGES_DATEMONTH` uses a definition-backed `select`
- `CHANGES_STAGE` uses a definition-backed `select`
- `CHANGENBR` is a link placeholder with an API binding

This is useful when the same dependency fields should be reused across several links.

## Common mistakes

### Mistake 1: only the final placeholder is part of Prompt Flow

Bad setup:

```text
Step 1: Prompt -> CHANGENBR
```

Why it fails:

- the API source still waits for `CHANGES_DATEMONTH` and `CHANGES_STAGE`
- those values were never collected

### Mistake 2: `Depends on` contains one combined line

Bad setup:

```text
CHANGES_DATEMONTH, CHANGES_STAGE
```

Correct setup:

```text
CHANGES_DATEMONTH
CHANGES_STAGE
```

### Mistake 3: name mismatch between configuration points

Be strict with naming.

Good rule:

- use one exact spelling everywhere
- avoid mixed variants such as `CHANGENBR`, `ChangeNBR`, and `CHANGE_NBR` in the same setup

Even when runtime matching is tolerant in some places, consistent naming avoids false diagnostics.

### Mistake 4: relying only on `Visible in Prompt`

`Visible in Prompt` is not the same as runtime inclusion.

If `CHANGES_DATEMONTH` and `CHANGES_STAGE` are not part of:

- the final URL
- a link API binding
- Prompt Flow

then they may still be missing from the actual runtime sequence.

For this pattern, Prompt Flow is the reliable inclusion mechanism.

## Troubleshooting: `Waiting for dependencies`

If the API load step shows:

```text
Waiting for dependencies: CHANGES_DATEMONTH, CHANGES_STAGE.
```

check these points:

1. Step 1 really contains both placeholders:
   `CHANGES_DATEMONTH`
   `CHANGES_STAGE`
2. `Depends on` uses the exact placeholder names on separate lines
3. the selected fields actually store non-empty values
4. the API load step points to the real target placeholder:
   `CHANGENBR`
5. the link binding connects that target placeholder to the source

## Real example summary

This is the complete pattern in one block:

```text
Placeholder source:
Name: P-Changes
Trigger: On dependency change
Depends on:
CHANGES_DATEMONTH
CHANGES_STAGE

Endpoint:
GET /changes/{{CHANGES_DATEMONTH}}/{{CHANGES_STAGE}}

Link URL:
https://domain.de/{{CHANGENBR}}

Link placeholders:
CHANGES_DATEMONTH
CHANGES_STAGE
CHANGENBR

Binding:
CHANGENBR -> P-Changes

Prompt Flow:
Prompt -> CHANGES_DATEMONTH, CHANGES_STAGE
API load -> CHANGENBR
Prompt -> CHANGENBR
```

This is the correct pattern for:

- two dependency placeholders outside the final URL
- one API-backed final select placeholder
- one final URL placeholder resolved from that select
