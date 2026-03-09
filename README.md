# Forge Prototype Builder

A [Claude Code plugin](https://docs.anthropic.com/en/docs/claude-code) that automates prototyping Figma designs using the Forge design system.

## What it does

When you ask Claude Code to build or prototype any UI, this skill runs a structured workflow:

1. **Understand the request** — Reads Figma frames (via the Figma MCP), verbal descriptions, or screenshots
2. **Map components** — Matches every UI element to a Forge component and presents a mapping table for approval before writing any code
3. **Build the prototype** — Scaffolds a working HTML or React prototype using real Forge components with correct imports and design tokens
4. **Identify gaps** — Creates proposed components (as Lit web components following Forge conventions) for anything missing from the design system
5. **Audit** — Validates component coverage, prop usage, and token compliance

The mapping step is the most valuable part — it validates your design against the design system before any code is written.

## Install

Copy the skill file into your Claude Code skills directory:

```bash
# Create the skills directory if it doesn't exist
mkdir -p ~/.claude/skills/forge-prototyper

# Copy the skill file
cp skills/forge-prototyper/SKILL.md ~/.claude/skills/forge-prototyper/SKILL.md
```

Or clone this repo and copy it:

```bash
git clone https://github.com/stevie2codes/forge-prototype-builder-plugin.git
cp forge-prototype-builder-plugin/skills/forge-prototyper/SKILL.md ~/.claude/skills/forge-prototyper/SKILL.md
```

## Prerequisites

This plugin works best with:

- **[Forge MCP server](https://www.npmjs.com/package/@tylertech/forge-mcp)** (`@tylertech/forge-mcp`) — Used for component lookup, API validation, design tokens, and icon search. The skill will still work without it, but component mapping will be less precise.
- **Figma MCP server** — Required if you're prototyping from Figma URLs or frames.

## Project setup

The skill expects this directory structure in your project (create what you need):

```
./prototypes/              — HTML prototypes (single .html files, no build step)
./prototypes/<name>/       — React sub-apps (only when needed, own package.json)
./proposed-components/     — Proposed Forge components with manifest.json
```

## Usage

The skill triggers automatically when you ask Claude Code to prototype, build, create, or implement any UI. Examples:

- "Build a settings form from this Figma frame"
- "Prototype a dashboard layout with a sidebar and data table"
- "Create a user profile card"
- Pasting a Figma URL

You can also invoke it directly:

```
/forge-prototyper
```

## Output

Each prototype includes:

- A working HTML file (or React app) using real Forge components
- A header comment listing all components used and gaps identified
- Proposed components for any design system gaps (as Lit web components with READMEs and demos)
- An audit summary covering component coverage, prop validation, and token usage

## Defaults

- **Plain HTML** unless the prototype requires complex state, drag-and-drop, or a React-only library
- **Forge web components** (`<forge-button>`, `<forge-text-field>`, etc.) — never custom one-off elements
- **Forge design tokens** for all colors, spacing, and typography — never hard-coded values
