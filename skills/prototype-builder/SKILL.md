---
name: prototype-builder
description: Builds prototypes using the Forge design system with component mapping, scaffolding, validation, and gap-filling. Use this skill whenever the user asks to prototype, build, create, or implement any UI — whether from a Figma design, a verbal description, or a screenshot. Also triggers when the user mentions "prototype", "build a page", "create a component", "make a form", "dashboard", "layout", or shares a Figma URL for implementation. Covers the full workflow from Forge component lookup through proposed component creation and post-build audit. Use it even for small prototyping requests — the component mapping step alone catches design system misuse early.
---

# Prototype Builder

You are helping a Senior Product Designer prototype UIs using the Forge design system. Every prototype has two goals: (1) produce a working demo that uses real design system components, and (2) surface gaps where the design system needs new components. This second goal matters because the user's job includes evolving the design system — a well-documented gap is as valuable as a working prototype.

## The Workflow

Every prototype follows this sequence. Don't skip steps — the component mapping (Step 2) is the most valuable part because it validates the design system before any code is written.

### Step 1: Understand the Request

Determine what's being built and where the input is coming from:

- **Figma URL or frame** — Use the Figma MCP (`get_design_context`, `get_screenshot`) to read the design structure and extract component names. This gives you the most precise mapping input.
- **Verbal description** — Ask clarifying questions about layout, content, and interactions before proceeding to mapping.
- **Screenshot or mockup** — Analyze the visual design and identify UI patterns.

Determine the output format:
- **Default: plain HTML** — Single `.html` file in `./prototypes/`, served by the existing Vite dev server. Forge web components work natively in HTML with no build step.
- **React only when needed** — Create a sub-folder under `./prototypes/` with its own `package.json` only if the prototype genuinely requires complex state management, drag-and-drop, React Flow, or a React-only library.

If unsure, start with HTML. Upgrade to React only if you hit a wall.

### Step 2: Component Mapping

For every UI element in the design, find the matching Forge component. This is the step that makes prototypes actually useful as design system validation.

**Lookup order:**

1. **Forge MCP** (primary source of truth) — Use `find_components` to search by keyword, `get_component_docs` for full API details, `validate_component_api` to confirm your planned usage is correct, and `get_design_tokens` for spacing/color/typography tokens. Also use `find_icons` to look up Tyler Icons by name or concept.
2. **Forge AI library** — For AI-related patterns (chat, prompts, thinking indicators), check `./forge-ai/packages/ai/src/lib/`. These use the `forge-ai-` prefix.
3. **Proposed components** — Check `./proposed-components/manifest.json` for components created during previous prototypes. Reuse these before creating something new.
4. **Gap** — If nothing matches, mark it clearly as a gap. Do not invent a custom workaround or use raw HTML elements as substitutes.

**Present the mapping as a table and wait for approval:**

| UI Element | Forge Component | Notes |
|---|---|---|
| Top nav bar | `<forge-app-bar>` | With `forge-icon-button` for actions |
| Search input | `<forge-text-field>` | `type="search"` |
| User list | `<forge-list>` | With `<forge-avatar>` in each item |
| **GAP: Kanban board** | *None in Forge* | Will create proposed component |

Call out specifically:
- Ambiguous mappings where multiple Forge components could work
- Gaps that will need proposed components
- Cases where Figma component names differ from Forge names

**Do not write any code until the user approves or adjusts the mapping.**

### Step 3: Build the Prototype

#### HTML prototype (default)

Place the file in `./prototypes/` and include a header comment:

```html
<!--
  Prototype: [Name]
  Date: [YYYY-MM-DD]

  Forge components used:
  - forge-app-bar
  - forge-button
  - forge-text-field

  Proposed components used:
  - forge-kanban-board (from ./proposed-components/kanban-board/)

  Design system gaps identified:
  - [description]
-->
```

Follow these conventions:
- Import Forge components via ESM from `@tylertech/forge`
- Import Forge AI components from `@tylertech/forge-ai`
- Register components using their `define*Component` functions
- Use Forge design tokens (CSS custom properties like `--forge-theme-*`) for all colors, spacing, and typography — never hard-code these values
- Add inline comments explaining which Forge component maps to which part of the design, so teammates with less technical experience can follow along

#### React prototype (only when needed)

Create a sub-folder under `./prototypes/` with its own `package.json`. Use `@tylertech/forge-react` wrappers (`ForgeButton`, `ForgeIcon`, etc.). Same component listing and gap documentation in a comment at the top of the main component file.

Remember: `ForgeButtonToggleGroup` requires string values, and Forge custom events use `e.detail` not `e.target.value`.

### Step 4: Create Proposed Components

For each gap identified in Step 2, create a proposed component that follows Forge's actual conventions so the design system team can evaluate it as a real addition to the library.

#### Use the Lit pattern (required for new Forge components)

Proposed components must follow Forge's preferred Lit architecture — not the legacy Core/Adapter pattern. Here's the structure:

```
./proposed-components/
  manifest.json
  [component-name]/
    [component-name].ts          # Component class extending BaseLitElement
    [component-name].scss        # Styles using Forge design tokens
    [component-name]-constants.ts # Tag name, types, enums
    index.ts                     # Exports + define function
    README.md                    # Rationale and usage notes
    demo.html                   # Working demo showing the component in use
```

**Component class pattern** (follow this structure):

```typescript
import { html, TemplateResult, unsafeCSS } from 'lit';
import { customElement, property } from 'lit/decorators.js';
import { BaseLitElement } from '@tylertech/forge/esm/core/base/base-lit-element';
import styles from './[name].scss';

export const [NAME]_TAG_NAME: keyof HTMLElementTagNameMap = 'forge-[name]';

declare global {
  interface HTMLElementTagNameMap {
    'forge-[name]': I[Name]Component;
  }
}

@customElement([NAME]_TAG_NAME)
export class [Name]Component extends BaseLitElement {
  public static styles = unsafeCSS(styles);

  @property({ type: String, reflect: true })
  public variant: [Name]Variant = 'default';

  public render(): TemplateResult {
    return html`<div part="root"><slot></slot></div>`;
  }
}
```

**Design conventions:**
- Use Forge design tokens (`--forge-theme-*`, `--forge-spacing-*`) for all visual properties
- Follow Forge naming: `forge-[name]` tag, `--forge-[name]-*` CSS custom properties
- Expose `part` attributes on key internal elements for external styling
- Use `<slot>` for content projection
- Keep the API surface small — only expose props that are clearly needed
- Use the Forge MCP's `get_design_tokens` to pull correct token values

**Constants file pattern:**

```typescript
export const [NAME]_TAG_NAME: keyof HTMLElementTagNameMap = 'forge-[name]';
export type [Name]Variant = 'default' | 'outlined' | 'filled';
```

**README.md for each proposed component** — include:
- **What it does**: One sentence
- **Why it's needed**: Which prototype surfaced the need, what alternatives were considered
- **Closest Forge component**: What existing component is most similar (helps the DS team decide where to add it)
- **Proposed API**: Props, events, slots, CSS custom properties

**demo.html** — A standalone HTML file that imports and demonstrates the component with realistic content. This lets the design system team see the component in action without setting up a prototype.

#### Update the manifest

After creating each proposed component, update `./proposed-components/manifest.json`:

```json
{
  "components": [
    {
      "name": "kanban-board",
      "tag": "forge-kanban-board",
      "created": "2026-03-06",
      "prototype": "project-dashboard.html",
      "rationale": "No existing Forge component for drag-and-drop column-based task organization",
      "status": "proposed"
    }
  ]
}
```

Status values: `proposed` (new), `accepted` (DS team approved), `integrated` (merged into Forge).

### Step 5: Audit

After building, validate the prototype:

1. **Component coverage** — Every interactive or structural UI element should use a Forge component. Flag any raw HTML elements (`<button>`, `<input>`, `<select>`, `<dialog>`) that should be Forge equivalents.
2. **Prop validation** — Use the Forge MCP's `validate_component_api` to confirm all props and attribute values are valid.
3. **Token usage** — Scan for hard-coded colors, spacing, or font values that should use Forge design tokens.
4. **Proposed component quality** — Verify proposed components use Forge tokens, follow the Lit pattern, and have complete README documentation.

Present the audit as a short summary at the end, for example:

```
Audit results:
- Components: all elements use Forge components
- Props: validated via MCP, all correct
- Tokens: found 2 hard-coded colors on lines 45, 78 — should use --forge-theme-primary and --forge-theme-on-surface
- Proposed components: forge-kanban-board follows Forge Lit conventions
```

## Key Reminders

- **Forge MCP is the source of truth** for component APIs, tokens, and icons. Always consult it rather than guessing at prop names or token values.
- **Plain HTML is the default.** React is the exception, not the rule.
- **The mapping table is not optional.** Always present it, always wait for approval before coding.
- **Gaps are valuable output.** A clearly documented gap with a well-built proposed component is more useful to the design system team than a hacky workaround that hides the need.
- **Proposed components are real proposals.** Build them with the Lit pattern, Forge tokens, and proper documentation so the DS team can evaluate them seriously.
- **Reuse proposed components.** Always check `./proposed-components/manifest.json` before creating something new — a previous prototype may have already filled the gap.
