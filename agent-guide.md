# Blui agent workflow

Start with [discovery](llms.txt), the [catalogue](components.md) and the [manifest](manifest.json). The bundled registry is a discovery preview. All 16 entries have installation disabled. Developer downloads are separate.

## Choose and compose

Read the relevant usage guide under Agents. Confirm the actual exports, props and dependencies in the host project. Use Container to bound page content and Stack for spacing. Use one primary action per task. For confirmation use Alert Dialog. For inline feedback use Alert. Keep sign-up examples separate from real authentication.

## Interaction and accessibility

Keep semantic labels even when visual labels hide. For text fields, show the inline label when empty, raise it on focus and hide it on a nonempty edit. Refocusing restores it. Keep feedback below the field. Use the compact phone prefix separately from the number. Check keyboard order, focus return, accessible names, contrast, wrapping and reduced motion.

## Verify before use

Compare the [manifest schema](registry/v0.1.0/schemas/manifest.schema.json) and [component contract schema](registry/v0.1.0/schemas/component.crd.schema.json) with the relevant records. Check sizes and hashes against a trusted manifest. Verify the host dependencies and inspect any conflicts before copying files. Run the host typecheck, build and browser checks. Report limitations and missing evidence. A schema check alone cannot establish runtime behavior.

## Local CLI preview

With the separately supplied local CLI and fixture, run these commands from the preview root using Node.js 22 or later.

- `node cli/blui.mjs list --registry preview`
- `node cli/blui.mjs search button --registry preview`
- `node cli/blui.mjs inspect button --registry preview --json`
- `node cli/blui.mjs validate --registry preview`

Use the local preview only for discovery. No installation or automatic update is enabled.
