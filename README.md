# CSS before JS

A skill for Claude that stops it writing JavaScript for UI behaviour the browser already does.

Ask Claude for an accordion, a modal, a dropdown, a tooltip, a sticky header or a fade-in on scroll, and you often get `useState`, `useEffect` and an event listener for something that HTML, CSS, Tailwind or shadcn/ui handles by itself. This skill makes Claude ask one question first: **who reads this value?** If only styling reads it, Claude uses HTML, CSS, Tailwind or shadcn/ui and writes no JavaScript.

Works with React, Next.js, Vue, Svelte, Angular, Astro and plain HTML. Written mainly for React and Next.js with Tailwind and shadcn/ui.

## What it changes

| Claude would have written | The skill makes it write |
|---|---|
| `useState` for hover or focus | `hover:`, `group-hover:`, `focus-visible:` |
| `useState` for an accordion | `<details name="...">` with `details-content:` |
| `useState` plus a click-outside handler for a dropdown | `popover` and `popoverTarget` |
| `useState` plus portal and focus trap for a modal | `<dialog>` with `commandfor` and `command` |
| `useEffect` plus `IntersectionObserver` for reveal on scroll | `animation-timeline: view()` |
| `useEffect` plus `resize` listener for responsive layout | `md:`, `@container` |
| Controlled input for show/hide of a field | `group-has-[:checked]:`, `has-checked:` |
| `useRef` to auto-grow a textarea | `field-sizing-content` |

It also lists the traps (for example, Radix and shadcn menus do not close on a router link click) and when JavaScript is the right answer, so it does not push CSS where real state is needed.

## Install

### Claude Code, as a plugin

```
/plugin marketplace add saifdev9/CSS-BEFORE-JS
/plugin install css-before-js@css-before-js
```

### Claude Code, copy the folder

```bash
git clone https://github.com/saifdev9/CSS-BEFORE-JS.git
mkdir -p ~/.claude/skills
cp -r CSS-BEFORE-JS/skills/css-before-js ~/.claude/skills/
```

For one project only, copy it to `.claude/skills/` inside that project instead.

### Claude.ai or the Claude app

Zip the `skills/css-before-js` folder (so `SKILL.md` is inside it) and upload it where you manage skills, if your plan allows custom skills.

## How it triggers

Claude loads it on its own when you write, change or review frontend UI: a component, menu, modal, form, animation or responsive layout. You do not need to call it.

## What it was checked against

The code in the skill was run, not just written.

- Tailwind 4.3.5, tw-animate-css 1.5.0, React 19.3.1, Next.js 16, shadcn CLI 4.24.
- About 45 checks in real Chrome 159 with JavaScript turned off, in a built Next.js app: accordion, dialog, popover, tooltip, form validation, carousel snap, container queries, sticky header, scroll animations, reduced motion and dark mode.
- All 87 Tailwind classes in the skill compile in Tailwind 4.3.5.
- Browser support comes from Baseline and MDN data. Firefox and Safari were not run; their support is taken from that data, and the skill marks newer features **(new)**.

Tailwind 3 does not have some of the classes (`starting:`, `has-*` variants, `field-sizing-content`, `@container`, `user-invalid:`). The skill says which version each one needs, so check the project's Tailwind version first.

## Files

```
.claude-plugin/plugin.json        plugin manifest
.claude-plugin/marketplace.json   lets /plugin marketplace add find it
skills/css-before-js/SKILL.md     the skill
```

## Contributing

Issues and pull requests are welcome, especially a pattern that still makes Claude reach for JavaScript. Please include the prompt and what Claude wrote.

## Licence

MIT. See [LICENSE](LICENSE).
