# Blui agent workflow

Start with [discovery](llms.txt), the [catalogue](components.md) and the [manifest](manifest.json). The bundled registry is a discovery preview. All 26 entries have installation disabled. Developer downloads are separate.

## Choose and compose

Read the relevant usage guide under Agents. Confirm the actual exports, props and dependencies in the host project. Use Container for page bounds, Box for surfaces, Flex for wrapping rows and Grid with direct GridItem children for columns. Use Stack for repeated spacing, Spacer for a single gap and Divider to separate related groups. Use Scroll Area for a named, bounded viewport. Use Panel Group with two Resizable Panels and its built-in Resize Handle. Use one primary action per task. For confirmation use Alert Dialog. For inline feedback use Alert. Keep sign-up examples separate from real authentication.

## Design rationale

Open the component usage and UX guide to see the user need, the relevant principles, design examples and review checks. The Design principles page groups these by topic. For filled fields, check whether the person can identify values after the label disappears.

## Interaction and accessibility

Keep semantic labels even when visual labels hide. For text fields, show the inline label when empty, raise it on focus and hide it on a nonempty edit. Refocusing restores it. Keep feedback below the field. Use the compact phone prefix separately from the number. Check keyboard order, focus return, accessible names, contrast, wrapping and reduced motion.

## Verify before use

Compare the [manifest schema](registry/v0.5.0/schemas/manifest.schema.json) and [component contract schema](registry/v0.5.0/schemas/component.crd.schema.json) with the relevant records. Check sizes and hashes against a trusted manifest. Verify the host dependencies and inspect any conflicts before copying files. Run the host typecheck, build and browser checks. Report limitations and missing evidence. A schema check alone cannot establish runtime behavior.

## Local CLI preview

With the separately supplied local CLI and fixture, run these commands from the preview root using Node.js 22 or later.

- `node cli/blui.mjs list --registry preview`
- `node cli/blui.mjs search layout --registry preview`
- `node cli/blui.mjs inspect panel-group --registry preview --json`
- `node cli/blui.mjs validate --registry preview`

Use the local preview only for discovery. No installation or automatic update is enabled.
