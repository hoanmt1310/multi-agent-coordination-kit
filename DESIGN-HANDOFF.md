# Design handoff

Disclosure: A paid kit is being validated; it does not exist yet. Nothing is for sale, and no waitlist or email collection is offered.

## Hand over rules and structure together

A useful design handoff includes a design system and original HTML that shows the intended structure. Screenshots support comparison, but screenshots alone leave the implementer guessing about layout, interaction, responsive behavior, and component states. Supply editable source and an explicit brief whenever those assets are available and authorized.

Use only original material and generic sample data. Record which files are the authoritative design reference, who owns them, and which revision is approved. If an asset's origin or permission is unclear, omit it until clarified. A familiar visual convention does not require copying another product's text, artwork, or markup.

## Write a bounded brief

State the audience, primary task, target screens, required interactions, supported viewports, themes, accessibility expectations, and acceptance checks. List constraints such as the existing component framework or a requirement to preserve semantic structure. Separate required behavior from exploratory visual suggestions.

- [ ] Link the original HTML and local styles through a manifest.
- [ ] Identify the authoritative tokens and component inventory.
- [ ] Provide desktop and mobile references with dimensions.
- [ ] Describe empty, loading, error, success, and disabled states.
- [ ] List known gaps and decisions still awaiting an owner.
- [ ] Set a review cap and name the final reviewer.

Do not put real customer records into a design fixture. Use fictional labels, synthetic values, and representative content lengths. Include long labels and empty fields where they matter to layout.

## Read budget and cache

Reading the design system and screen HTML counts toward the UI screen budget, never a separate budget (see `QUOTA-AND-TOKEN-BUDGET.md`). Read the design system once per project and cache a summary of tokens/colors/typography/spacing of at most 1,500 tokens. Record source revision and refresh when the system changes.

Per screen, read only the HTML sections the task touches plus the shared layout wrapper. If the full read would exceed 40% of the budget, ask the designer for a condensed per-screen spec and pass that plus relevant HTML. A cached summary never replaces real HTML for complex layouts.

## Check design tokens explicitly

Document token names, values, intended use, and any theme variation. Tokens should communicate a system instead of a collection of isolated values.

- **Color:** surfaces, text, borders, emphasis, semantic feedback, and contrast expectations.
- **Type:** font families with fallbacks, sizes, weights, line heights, and heading relationships.
- **Spacing:** scale, container padding, gaps, and component internal spacing.
- **Radius:** corner choices and where each applies.
- **Component states:** default, hover, focus, active, disabled, loading, and error.

Mark unverified contrast or font availability as unresolved. Token consistency does not by itself establish readability or keyboard accessibility. Specify checks that cover the intended user task.

## Check structure and responsive behavior

Inspect the document hierarchy, semantic landmarks, heading order, component boundaries, content order, and navigation. Record containers, columns, wrapping rules, maximum widths, alignment, overflow behavior, and sticky or fixed positioning.

Desktop and mobile need explicit expectations. Explain which elements stack, collapse, move, or disappear, and why. Preserve essential content and actions when space becomes constrained. Include at least one intermediate width check where the layout transitions; two attractive endpoint screenshots can conceal a broken middle range.

Original HTML is a structural reference, not an instruction to copy every implementation detail blindly. Review semantics, behavior, and compatibility with the destination application before integration.

## Verify side by side

Render the reference and implementation with identical sample data, viewport, theme, zoom, and state. Compare hierarchy first, then layout, typography, spacing, color, and component states. Record discrepancies using the UI defect template and attach references to the compared revisions.

- [ ] Primary task works with keyboard input.
- [ ] Required states match their documented behavior.
- [ ] Content remains usable at desktop, mobile, and transition widths.
- [ ] Differences are either corrected or explicitly accepted.
- [ ] Evidence identifies the tested source and implementation revisions.

## Failure modes and change scope

A token-only update changes visual variables while preserving structure. It cannot reliably repair the wrong content order, missing containers, unsuitable component boundaries, or an incorrect responsive model. If the reference needs structural changes, label the task as a structural rebuild and revise scope, budget, and acceptance checks before continuing.

Avoid treating every mismatch as a color problem. Missing states, unavailable fonts, excessive content trimming, and screenshots captured under different conditions can all produce misleading comparisons. Preserve unresolved differences in the handoff instead of declaring visual completion from a single favorable image.
