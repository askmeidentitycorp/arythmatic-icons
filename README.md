# Arythmatic icons

Arythmatic's own icon set, shared by every app: Notes (web and mobile), CRM, LMS, Meetings and the rest.

- **UI icons** (`svg/ui/`, 74): every control in an app, such as navigation, actions, editor tools and status. They are one colour and take the text colour.
- **Space icons** (`svg/space/`, 27): what a user picks for a space or workspace. The line takes the space's tint, with one amber detail.

Open `dist/preview.html` in a browser to see them all.

## Style rules

Follow these when adding or changing an icon:

- **Grid:** 24 × 24 viewBox, with the drawing kept inside about 2.5 to 21.5.
- **Line:** 1.75px, round caps and round joins, and `fill="none"` by default.
- **Colour:** draw in `currentColor`. Small solid parts, like the dots in ⋯ or a list's bullets, use `fill="currentColor" stroke="none"`.
- **Amber detail:** space icons only, at most one per icon. Mark it `class="ary-accent"` with `stroke="#F0A000"`, or for a solid part `fill="#F0A000" stroke="none"`. UI icons never have one, and the build refuses one that does.
- **Shapes:** use `<path>` elements only, no `<circle>` or `<rect>`, so every platform can draw them with the same code.
- **Corners:** soft, about a 2 to 3.5 radius on boxes. Prefer simple, slightly rounded shapes that still read at 16 to 20px.

## Using them

| App | Use |
|---|---|
| **Any web app** (Vue, React, plain HTML) | The SVG files in `svg/`. Inline them, or load them through your icon component. Set `color` to change UI icons. Space icons' amber can be restyled through `.ary-accent`. |
| **React Native** | `dist/react-native/uiPaths.ts` and `dist/react-native/spaceIcons.ts`, drawn with `react-native-svg`. The Notes mobile app's `src/icons` and `src/theme/spaceIcons.ts` hold this data. |
| **Anything else** | `dist/icons.json`, which has every icon's paths, each tagged `line`, `dot`, `accent` or `accentFill`, plus space labels and groups and UI aliases. |

Install it as a git dependency, pinned to a tag:

```bash
npm install github:askmeidentitycorp/arythmatic-icons#v1.0.0
```

Then import `@arythmatic/icons/icons.json`, `@arythmatic/icons/react-native/uiPaths` or `@arythmatic/icons/svg/ui/Bell.svg`. The repo is private, so CI needs read access to it, such as a deploy key or a token with `repo` read.

UI icon names match lucide's (`ChevronLeft`, `Trash2`, `Share2` and so on), so swapping an app over from lucide is mostly a change of imports. `meta.json` lists the aliases, such as `Home` for `House` and `MoreHorizontal` for `Ellipsis`.

A space stores its chosen icon as `ary:<key>`, for example `ary:rocket`.

## Changing the set

1. Edit or add an SVG in `svg/ui/` or `svg/space/`, following the rules above. A new space icon also needs an entry in `meta.json` with its `key`, `label` and `group`.
2. Run `npm run build`. It checks the rules and regenerates everything in `dist/`.
3. Check `dist/preview.html`, commit `svg/`, `meta.json` and `dist/` together, and tag a new version.
4. Update the apps that use the set. The Notes mobile app currently keeps a copy, so replace its `src/icons/paths.ts` and `src/theme/spaceIcons.ts` data from `dist/react-native/`.

The "Space icons" and "UI icons" boards in the *Notes mobile redesign* design file show the same drawings.
