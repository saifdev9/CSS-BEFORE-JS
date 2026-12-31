---
name: css-before-js
description: Use whenever writing, changing or reviewing frontend UI (component, menu, modal, form, animation, responsive layout) in React, Next.js, Vue, Svelte, Angular, Astro or HTML, so that CSS, Tailwind, shadcn/ui or native HTML does the job before any JavaScript is written.
---

# CSS before JS

If HTML, CSS, Tailwind or a component library already in the project (shadcn/ui) can do it, do not write JavaScript for it.

Why: UI state kept in JS adds bundle size, re-renders and hydration bugs, and nothing works until the script has loaded. It also rebuilds, usually worse, what the browser already does: Esc, focus, keyboard, touch, reduced motion.

## Ask first: who reads this value?

Ask it before typing `useState`, `useEffect`, `useRef`, `addEventListener` or `"use client"` for UI (`ref()`, `$state`, `signal()` in other frameworks).

- **Only styling reads it** (open, hovered, focused, checked, invalid, scrolled, screen size, theme): the browser already tracks it. Use the tables below.
- **Something else reads it** (a request, the URL, storage, a calculation, other logic): it is real state. Go to "When JS is right".

## Order of choice

1. **HTML element or attribute, styled with Tailwind or CSS.** Ships no JS.
2. **The project's component library, uncontrolled:** its own Trigger plus `defaultOpen` or `defaultValue`. No `open`, `onOpenChange` or `useState`.
3. **Your own JS**, as little as possible.

Look at `package.json` and `components/ui` first: the Tailwind version, the shadcn base (Radix or Base UI) and which components exist.

Start at step 2 when the project already has that component (one app should not have two kinds of dialog), or when the widget needs arrow keys or managed focus that HTML does not give (action menu, tabs, combobox).

Any installed library counts. If AG Grid, React Hook Form or TanStack Query has an option for it, use the option.

## Write this instead

**(new)** = works in current Chrome, Edge, Firefox and Safari but not in older versions; see "Browser support". No mark = safe everywhere.

### Interaction

| Instead of | Write |
|---|---|
| `onMouseEnter` / `onMouseLeave` + state | `hover:`, `group-hover:`, `peer-hover:` |
| `onFocus` / `onBlur` / pressed state | `focus-visible:`, `focus-within:`, `active:` |
| State for a selected card, switch or segmented control | A real radio or checkbox inside `<label className="has-checked:border-primary">` |
| State to reveal a field when an option is picked | `hidden group-has-[#delivery:checked]:block` |
| Your own `isOpen` to rotate a chevron | `group-open:rotate-180` in `<details>`; `group-aria-expanded:rotate-180` in a shadcn trigger that has `group` |
| `onClick={() => router.push()}` on a card | `relative` on the card, `<Link className="after:absolute after:inset-0">` inside; other buttons in it get `relative z-10` |
| `scrollIntoView()` on click | `<a href="#faq">`, `scroll-smooth` on `<html>`, `scroll-mt-24` on the target |
| `matchMedia` to follow the system theme | `dark:`, `scheme-light-dark`. A saved light/dark switch does need JS: `next-themes` |

### Open and close

| Instead of | Write |
|---|---|
| State for an accordion, FAQ or collapsible | `<details>`; the same `name` on each allows one open at a time (new) |
| State, portal, Esc and scroll lock for a modal | shadcn `Dialog`; without shadcn, `<dialog>` + `commandfor` (new) |
| State + outside-click listener for a dropdown | shadcn `DropdownMenu` for an action menu; `popover="auto"` + `popoverTarget` for links or other content (new) |
| Timers for a tooltip | `delay-150 group-hover:opacity-100 group-focus-within:opacity-100`; shadcn `Tooltip` if it could run off screen |
| State for a mobile menu | shadcn `Sheet`, or a `popover` (new) |
| `activeTab` state | shadcn `Tabs defaultValue`; links to `?tab=` if the tab should be shareable |
| `expanded` state for "Read more" | `line-clamp-3 group-has-checked:line-clamp-none` + a checkbox in the label |

### Layout and text

| Instead of | Write |
|---|---|
| `useMediaQuery`, `useIsMobile`, `innerWidth`, resize listener | `md:`, `max-md:`, `hidden md:block` |
| `ResizeObserver` so a component fits its box | `@container` on the parent, `@md:` on the child |
| Touch detection | `pointer-coarse:` |
| Columns, equal heights or image ratio worked out in JS | `grid-cols-[repeat(auto-fit,minmax(16rem,1fr))]`, `grid-rows-subgrid`, `aspect-video object-cover` |
| `--vh` fix on mobile | `h-dvh` |
| `text.slice(0, 100) + "…"` | `truncate`, `line-clamp-3` |
| `i % 2`, `i === items.length - 1` | `odd:`, `not-last:border-b`, `divide-y` |

### Forms

| Instead of | Write |
|---|---|
| `touched` + `onBlur` error state | `required`, `type="email"`, `minLength`, `pattern`, then `user-invalid:` and `peer-user-invalid:block` |
| Growing a textarea from `scrollHeight` | `field-sizing-content min-h-16` (new); shadcn `Textarea` has it |
| Label that floats on focus | `placeholder=" "`, `peer-placeholder-shown:`, `peer-focus:` |
| Custom select or date picker only for looks | shadcn `NativeSelect`, `<input type="date">` |
| Enter-key, reset or click-to-focus handlers | `type="submit"`, `type="reset"`, `<label htmlFor>` |

If the form already uses React Hook Form or Zod, keep rules and messages there and style with `aria-invalid:`.

### Scroll and motion

| Instead of | Write |
|---|---|
| Scroll listener for a sticky header, sidebar or table head | `sticky top-0` |
| Scroll listener for a header shadow, progress bar or parallax | `animation-timeline: scroll()` (new) |
| `IntersectionObserver` or `whileInView` to fade in | `animation-timeline: view()` (new) |
| framer-motion for hover, fade or slide | `transition`; `animate-in fade-in slide-in-from-bottom-4` from `tw-animate-css`, which shadcn installs |
| `mounted` flag or `setTimeout` to animate in | `transition-opacity starting:opacity-0` (new) |
| `scrollHeight` to animate height | `grid grid-rows-[0fr]` to `grid-rows-[1fr]`, child `min-h-0 overflow-hidden` |
| Timers for a stagger | `style={{ "--i": i }}` + `[animation-delay:calc(var(--i)*60ms)]` |
| JS ticker | CSS keyframes, second copy with `aria-hidden`, pause on hover |
| Drag or snap logic for a carousel | `flex snap-x snap-mandatory overflow-x-auto`, items `shrink-0 snap-start`; shadcn `Carousel` if it needs arrows |
| Reduced-motion check | `motion-safe:`, `motion-reduce:` |
| Loading look | shadcn `Skeleton` or `Spinner`; else `animate-pulse`, `animate-spin` |
| Observer to lazy-load images | `loading="lazy"`; `next/image` already does it |

No Tailwind? The same CSS sits underneath: `[open]`, `:popover-open`, `:has(:checked)`, `:user-invalid`, `@container`, `@starting-style`.

## Recipes

FAQ, one open at a time, smooth height:

```jsx
<details name="faq" className="group border-b details-content:grid details-content:grid-rows-[0fr] details-content:transition-[grid-template-rows,content-visibility] details-content:duration-300 details-content:transition-discrete open:details-content:grid-rows-[1fr]">
  <summary className="flex cursor-pointer list-none items-center justify-between py-3 [&::-webkit-details-marker]:hidden">
    {question}
    <ChevronDown className="size-4 transition-transform group-open:rotate-180" />
  </summary>
  <div className="min-h-0 overflow-hidden">{answer}</div>
</details>
```

Dropdown that closes on outside click and Esc, and flips at the screen edge:

```jsx
<button popoverTarget="account">Account</button>
<nav id="account" popover="auto" className="m-auto w-48 rounded-lg border p-2 [position-area:bottom_span-right] [position-try-fallbacks:flip-block,flip-inline]">
  {links}
</nav>
```

`m-auto` centres the menu in browsers that lack `position-area` (new). Router links inside it need one more step, see Traps.

Modal without shadcn. Put `has-[dialog:modal]:overflow-hidden` on `<html>` to lock scrolling:

```jsx
<button commandfor="edit" command="show-modal">Edit</button>
<dialog id="edit" closedby="any" aria-labelledby="edit-title" className="m-auto rounded-xl p-6 opacity-0 transition-[opacity,display,overlay] duration-200 transition-discrete backdrop:bg-black/50 open:opacity-100 starting:open:opacity-0">
  <h2 id="edit-title">Edit profile</h2>
  <form method="dialog"><button>Close</button></form>
</dialog>
```

Fade in on scroll, in the global CSS file:

```css
@keyframes reveal { from { opacity: 0; translate: 0 24px; } }

@utility reveal-on-scroll {
  @media (prefers-reduced-motion: no-preference) {
    @supports (animation-timeline: view()) {
      animation: reveal linear both;
      animation-timeline: view(); /* after the shorthand, which resets it */
      animation-range: entry 0% entry 60%;
    }
  }
}
```

A header shadow has the same shape with `animation-timeline: scroll(root)` and `animation-range: 0 80px`. A progress bar uses `scroll(root)` with no range.

## Traps

These compile without an error and then fail.

- **A `required` field inside a CSS-hidden block still validates** and blocks submit with no message, and its value is still sent. A field that is both hidden and required is logic: render it conditionally in JS.
- **Router links do not close the menu they sit in** (`next/link`, `RouterLink`), because the page never reloads. In a `Sheet` or `Dialog`, wrap each one: `<SheetClose asChild><Link …/></SheetClose>` on Radix, `<SheetClose render={<Link …/>} nativeButton={false}>` on Base UI. `DropdownMenu` items close by themselves. On a native `popover`, put `onClick={(e) => e.currentTarget.hidePopover()}` on it in a small client leaf. None of this needs an `open` state.
- **`<details>` is not a dropdown.** It stays open on an outside click. Use `popover`.
- **Scroll animation in classes:** both parts need the same prefix, `motion-safe:animate-[…] motion-safe:[animation-timeline:view()]`. With different prefixes nothing animates.
- **`open:` already covers `<details>`, `<dialog>` and popovers.** `popover-open:` and `light:` do not exist in Tailwind.
- **`data-open:` matches Base UI parts only.** Radix parts need `data-[state=open]:`, unless the CSS imports `shadcn/tailwind.css`, which makes `data-open:` match both.
- **Current page is `aria-[current=page]:`**, not `aria-current-page:`.
- **Tailwind's reset removes the browser's centring.** `<dialog>` and popovers need `m-auto` or they stick to the top left corner.
- **`peer-*` only works on later siblings.** Put the error text after the input.
- **Tailwind version:** `starting:`, `has-checked:`, `not-last:`, `field-sizing-content` and built-in `@container` need 4.0; `user-invalid:`, `details-content:` and `pointer-coarse:` need 4.1. On 3.4 write `has-[:checked]:`, `[&:user-invalid]:`, `[field-sizing:content]`, and `@layer utilities` instead of `@utility`.

## React and Next.js

- Nothing in the tables needs `"use client"`. One `useState` for hover turns that file and everything it imports into client code.
- shadcn's interactive parts bring their own `"use client"`. Use them straight from a Server Component and pass server-rendered children in.
- When a handler is needed, move only that element into a small leaf (`CopyButton`) and keep the section on the server.
- Active nav link: `usePathname` in a small `NavLink` leaf that sets `aria-current="page"`. The navbar itself stays on the server.
- Reading `window` or `matchMedia` while rendering causes hydration mismatches and layout jumps. CSS breakpoints cause neither.
- Inputs that drive CSS stay uncontrolled: `defaultChecked`, not `checked`.
- Loading server data: `loading.js` or `<Suspense fallback={<Skeleton />}>`, not a loading state.
- CSS cannot animate out something React removes. Use `<ViewTransition>` (React 19.3+) with `startTransition` before adding framer-motion.
- Attribute spelling in JSX: `popover="auto"` (React drops a bare `popover`), `popoverTarget` in camelCase, `commandfor` and `closedby` in lowercase.
- TypeScript does not know `commandfor` yet. Spread it: `{...{ commandfor: "edit", command: "show-modal" }}`.

## Other frameworks

The tables apply as they are. HTML attributes keep their HTML spelling (`popover`, `popovertarget`, `commandfor`).

| Framework | Do not reach for | Notes |
|---|---|---|
| Vue, Nuxt | `ref(false)` + `@mouseenter` / `v-if`; VueUse `useMediaQuery`, `useElementHover`, `useWindowScroll`, `useIntersectionObserver` | Links get `router-link-active` and `aria-current` for free. `<Transition>` only when Vue really adds or removes the element. shadcn-vue |
| Svelte, SvelteKit | `$state(false)` + `onclick`; `bind:innerWidth`, `bind:scrollY`, `bind:clientWidth` | `transition:` only when Svelte adds or removes the element. shadcn-svelte |
| Angular | `signal(false)` + `(mouseenter)`; `@HostListener('window:scroll')`; CDK `BreakpointObserver` | `@angular/animations` is deprecated: use `animate.enter` / `animate.leave` with a CSS class. spartan/ui |
| Solid, Qwik, Preact, Lit | `createSignal`, `useSignal`, `useState`, `@state` | |
| Astro | `<script>` or a `client:*` island for UI state | Plain `.astro` markup ships no JS |
| HTML, Alpine, jQuery, Blade | `x-data="{ open: false }"`, `classList.toggle` | |
| React Native, Expo | | Skip this skill: there is no HTML or CSS there |

## Browser support

Checked against the Baseline data in December 2026.

- **(new), and only decoration** (fade, smooth height, growing textarea): use it. Older browsers skip the effect.
- **(new), and it carries the behaviour:** check it against the browsers the project supports. If they go lower, use the library component.
  - `commandfor`: Chrome 135, Firefox 144, Safari 26.2 (all of 2025). On anything older the button does nothing.
  - `popover`: Chrome 114, Firefox 125, Safari 17. Before iOS 18.3 a tap outside does not close it.
- **Not in every browser yet:** `interpolate-size`, `appearance: base-select`, `::scroll-button`, `scroll-state()`, `interestfor`. Extra polish only, never the only way something works.
- Firefox skips exit animations of `display`: the element closes at once. That is fine.
- Not sure about a feature? Look it up on MDN or caniuse, do not guess.

## When JS is right

Write JS when at least one is true:

- Something besides styling needs the value: a request, the URL, storage, analytics, other logic.
- The output is computed from input: live total, character counter, search as you type.
- Something other than a click has to open or close it: a dialog that closes after a save succeeds, a toast after a request.
- It needs a browser API that HTML does not expose: clipboard, `localStorage`, file reading, drag and drop, infinite scroll.
- It depends on scroll direction or on which section is current.
- Correct keyboard or screen reader behaviour needs it and no installed component provides it.
- The user asked for JS or named a library.

Keep it small: one leaf component that toggles one `data-*` or `aria-*` attribute, while CSS does the visuals.

Do not fake it in CSS either:

- No checkbox or radio hacks for modals, menus or tabs. They have no Esc, no focus handling and the wrong role. Go to step 2.
- Nothing reachable by hover only. Add `group-focus-within:`, and `pointer-coarse:` for touch.
- No chains of `:has()` that imitate app logic.
- Do not render a heavy component (chart, data grid) twice for two breakpoints. Restyle one.

## Before you finish

Search your change for `useState`, `useEffect`, `useRef`, `addEventListener`, `matchMedia`, `innerWidth`, `classList`, `motion` and `"use client"`. For each hit, name what besides styling reads it. No answer means replace it with a row above. If JS stays for a UI behaviour, tell the user why in one line.

This covers code you are writing or were asked to change. Leave other working JS alone, and mention it in one line at most.
