---
name: uislop
description: Rules for avoiding generic AI-looking UI. Load before creating, restyling or reviewing any web page, component, app screen, dashboard or user-facing UI copy.
---

# UI slop rules

Target: $ARGUMENTS (files to audit and fix; none means the UI being worked on now).

Apply these while writing UI, then check the rendered result against them. An existing design system or an explicit user request wins over any rule here.

Reuse the project's existing components, and check empty, loading, error and narrow-screen states.

The test for every visual element and string: does it tell the user where they are, what state things are in, or what to do next? If not, delete it.

<!-- Condensed from https://gist.github.com/birep/bb865b2799d3f86d55fde62d7911afbb (public domain). -->

## Copy

- **Leaked context:** never show the prompt, tech stack, architecture, database fields or server state to the user ("100% client-side", "Built with React", "Real services, no mocks", "Your upload is in the queue"). Privacy or status text stays only if the user needs it to decide something.
- **Marketing voice:** no "elevate", "supercharge", "unleash", "streamline", "empower", "seamless", "intuitive", no "not just X, it's Y", no slogans on login or empty screens. Use literal nouns and verbs: "Open tasks", not "Ready to unleash today's potential?".
- **Redundant hints:** no sentence beside a button that repeats the button; fix the label instead. Don't use a disabled button's label as an instruction.

## Decoration

- **Eyebrows:** no small uppercase or monospace labels above headings (`01 // OVERVIEW`, `SYSTEM STATUS: OPTIMAL`). Monospace is for code, terminal output and serial numbers.
- **Badges:** only for exceptional or changing states ("Disconnected", "Syncing 3 items"). Nothing for normal, permanent ones ("Active", "Verified", "Live"). Animate only while a process is running.
- **Emoji and icons:** no emoji in headings, buttons, navigation or lists. Use one consistent icon set, and only where an icon adds meaning.
- **Motion and effects:** no parallax, glassmorphism, glows, animated borders or entrance animations unless they communicate a change. Respect `prefers-reduced-motion`.

## Color and type

- **Purple default:** no unrequested indigo/violet primary, diagonal gradients or blurred aurora blobs. Use high-contrast neutrals and one deliberate accent in a flat color.
- **"Tasteful" default:** cream background, editorial serif, monospace accents and terracotta or sage is the same cliché in different colors. Choose a look that fits the subject and the people using it.

## Layout

- **Cards:** don't wrap everything in rounded bordered boxes, nest cards, or add colored tabs or notches to their edges. Separate content with spacing, type scale and divider rules.
- **Hierarchy:** don't give everything equal weight in an identical card grid. Make the main task large and secondary details compact.

## Finish with aislop

Once the UI is written, run the `aislop` skill, if installed, on the files that hold its visible text.

## Reviewing existing UI

When asked to audit, fix the target in place without changing behavior or removing accessible labels, then report each change as `file:line` with the rule it broke, or say nothing was found.
