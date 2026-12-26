# wp-block-sass-utilities

Sass utilities for WordPress block themes: functions, mixins and variables. Everything is built on the custom properties WordPress generates from `theme.json`, so the package has no colors, sizes or fonts of its own. A theme supplies those, and the package reads them.

It's one part of a theme's SCSS, not the whole of it. The utilities live in `config/`. Ready-made button, card and menu mixins live separately in `components/`, and a theme loads them only if it wants them.

## What's In It

### Utilities (`config/`)

| Module | Provides |
|---|---|
| Functions | `preset()`, `color()`, `font()`, `font-size()`, `spacing()`, `line-height()`, `custom()`, `custom-color()`, `wp-slug()`, `px-to-rem()`, `grid-width()` |
| Breakpoints | `$breakpoints` map |
| Tokens | `$color-tokens`, `$color-pairs`, `pair()`, `background-classes()` |
| Grid | `$grid-*` variables, `$fluid-padding` |
| Layout | `breakpoint()`, `breakpoint-up()`, `breakpoint-between()`, `auto-grid()`, `fullwidth()`, `no-break()` |
### Components (`components/`)

| Module | Provides |
|---|---|
| Button | `button()` |
| Card | `card()`, `card-title()`, `card-body()`, `card-actions()`, `card-side()` |
| Menu | `menu()`, `menu-horizontal()`, `menu-vertical()` |

## Installing

The package needs Dart Sass 1.33.0 or later, which is the first version with `math.div()`. LibSass and node-sass can't compile it, because they have no `@use`. The requirement is listed as a peer dependency, so the theme provides its own copy of `sass`.

Add the package from its git repository with yarn:

```sh
yarn add wp-block-sass-utilities@git+https://example.com/your-org/wp-block-sass-utilities.git
```

Then tell Sass where to find it. How depends on the build tool. With the `sass` CLI:

```sh
sass --load-path=node_modules assets/scss/style.scss assets/css/style.css
```

With a bundler, add `node_modules` to the Sass `loadPaths` option.

## Using It

```scss
@use 'wp-block-sass-utilities/config' as config;

.entry-title {
	color: config.color('contrast');
	margin-bottom: config.spacing(40);
}

.entry-grid {
	@include config.auto-grid(3);
}
```

The components are loaded separately:

```scss
@use 'wp-block-sass-utilities/config' as config;
@use 'wp-block-sass-utilities/components' as components;

.wp-block-button__link {
	@include components.button;
}

.entry-card {
	@include components.card;
	@include config.breakpoint-up(md) {
		@include components.card-side;
	}
}
```

### Ways to Load It

There's more than one way to load the utilities. Which is best depends on how many files use them.

| Way | In a file | Notes |
|---|---|---|
| With a namespace | `@use 'wp-block-sass-utilities/config' as config;` gives `config.color('base')` | Always clear where a name comes from. Good for a few files. |
| Without a namespace | `@use 'wp-block-sass-utilities/config' as *;` gives `color('base')` | Shorter calls. See the note on names below. |
| A local file that forwards the package | `@use 'config' as *;` | One place for configuration and a short import in every file. Good for a theme with many partials. |
| Injected by the build | Nothing, because the build adds the `@use` | The Sass loader's `additionalData` option can prepend it to every file. The files can't be read on their own. |

**The local file.** Create a file such as `_config.scss` in the theme's SCSS folder with one line:

```scss
@forward 'wp-block-sass-utilities/config';
```

Files in that folder then use `@use 'config' as *;`, and files in subfolders use `@use '../config' as *;`. Configuration goes on the `@forward`, in one place:

```scss
@forward 'wp-block-sass-utilities/config' with (
	$breakpoints: ( sm: 600px, md: 782px, lg: 1200px )
);
```

The entry stylesheet should load that file before anything else, because Sass allows configuring a module only the first time it loads. Leave out `as *` and the calls need a prefix: `@use 'config';` gives `config.color('base')`.

**Names without a namespace.** `color`, `font` and `custom` are common names. A function called `color()` takes priority over the CSS `color()` function. A stylesheet that never uses the CSS one is unaffected. One that does should keep a namespace.

## Color Mappings

The components assume the theme defines these slugs in `settings.color.palette` in `theme.json`:

| Slug | Role |
|---|---|
| `black`, `white` | Fixed colors that every palette includes |
| `base` | Page background |
| `contrast` | Body text, and the main color for buttons and UI |
| `accent-1` through `accent-6` | Highlight colors |

A theme that defines them needs no configuration. A theme that doesn't can still use every function and mixin, and points the components at its own slugs through configuration (see below). The slugs can be palette colors or custom colors.

### Palette and Custom Colors

Not every color needs to be in the Block Editor. `color()` looks for the slug in both places:

```css
var(--wp--preset--color--red-dark, var(--wp--custom--color--red-dark))
```

The palette color wins when it exists, and the custom color is the fallback. So a slug can live in either place, and nothing needs configuring. The cost is longer CSS, and a slug that exists in neither place fails silently in the browser rather than at compile time.

For this to work, custom colors have to be defined in `theme.json` in one specific way: under `settings.custom.color`, with the key matching the slug.

```json
{
	"settings": {
		"color": {
			"palette": [
				{ "slug": "base", "color": "#ffffff", "name": "Base" },
				{ "slug": "contrast", "color": "#111111", "name": "Contrast" }
			]
		},
		"custom": {
			"color": {
				"red-dark": "#8a1c1c",
				"gray-900": "#1f2937"
			}
		}
	}
}
```

WordPress turns that into `--wp--custom--color--red-dark`. Keys are kebab-case, because WordPress converts camelCase keys to kebab-case and the package builds the name from the slug as written. Custom colors sit one level deep under `settings.custom.color`. Nested groups aren't supported.

WordPress generates `.has-*` classes for palette colors only, so custom colors have none.

### Color Pairs

Sass can't calculate contrast for colors that are CSS custom properties, because their values only exist in the browser. So the package asks for the pairing outright. `$color-pairs` maps each background color slug to the slug of the text color that reads well on it:

```scss
$color-pairs: (
	'base': 'contrast',
	'contrast': 'base',
	'accent-1': 'base',
	'accent-2': 'contrast',
);
```

`pair('accent-1')` returns `'base'`, and `color(pair('accent-1'))` returns `var(--wp--preset--color--base)`. A slug with no entry raises an error that lists the known keys.

Pairs work with custom colors too, because `color()` finds a slug in either place:

```scss
$color-pairs: (
	'base': 'contrast',
	'red-dark': 'base', // A custom color.
);
```

### Background Classes

`background-classes()` emits a `.has-{slug}-background-color` class for every background in `$color-pairs`, with the paired text color and link color:

```scss
@include config.background-classes;
```

WordPress generates these classes for palette colors only, and doesn't set a text color on them. This mixin covers both, so custom colors get a class too. For palette colors the background rule repeats what core already outputs, with the same value. It's a mixin, so nothing is emitted until a theme calls it.

The defaults pair `black` with `white` and `white` with `black`. They also assume `accent-2` through `accent-6` run from dark to light, so the darker accents take `base` text and the lighter ones take `contrast` text, and that `accent-1` reads well with `base` text. A theme whose accents run in a different order should override the whole map.

## Configuring

Every variable is declared with `!default`, so a theme overrides it with `with (...)` on the first `@use`:

```scss
@use 'wp-block-sass-utilities/config' as config with (
	$breakpoints: (
		sm: 600px,
		md: 782px,
		lg: 1200px,
	),
	$color-pairs: (
		'base': 'contrast',
		'contrast': 'base',
		'accent-1': 'base',
		'accent-2': 'contrast',
	)
);
```

The components are configured the same way, on their own `@use`:

```scss
@use 'wp-block-sass-utilities/components' as components with (
	$button-background: 'accent-1',
	$button-hover-background: 'contrast',
	$card-radius: config.custom('radius', 'card')
);
```

Components read `$color-pairs` from the utilities, so the utilities are configured first.

Sass allows configuration only once, on the first load of a module. If a theme uses the package in several files, the `with (...)` belongs in one entry file that loads first. Other files then use the package without `with`.

## Variable Reference

### Breakpoints, Grid and Tokens

| Variable | Default | Purpose |
|---|---|---|
| `$breakpoints` | `xs` through `2xl` | Names and widths for the breakpoint mixins |
| `$color-tokens` | `black`, `white`, `base`, `contrast`, `accent-1` to `accent-6` | Lists the color slugs the components expect. Nothing reads it |
| `$color-pairs` | See above | Text color for each background color |
| `$grid-columns` | `3` | Default maximum columns for `auto-grid()` |
| `$grid-min-cols` | `2: 24rem, 3: 18rem` | Minimum column width by column count |
| `$grid-min-col` | From `$grid-min-cols`, or `18rem` | Minimum column width for the default column count |
| `$grid-gap-min`, `$grid-gap-max` | `1.5rem`, `2rem` | Range of the fluid gap. The maximum is a literal because container queries can't use `var()` |
| `$grid-gap` | `clamp()` between the two | Gap between columns |
| `$grid-container` | Calculated | Container width at which the default grid fits |
| `$fluid-padding` | `clamp(1.5rem, 1rem + 3.4375vw, 4rem)` | Padding for cards and grid items |

### Components

The variables below belong to `components/`, and are configured on `@use 'wp-block-sass-utilities/components'`.

### Button

| Variable | Default |
|---|---|
| `$button-background` | `'contrast'` |
| `$button-hover-background` | `'accent-1'` |
| `$button-radius` | `9999px` |
| `$button-padding` | `spacing(20) spacing(40)` |
| `$button-text-transform` | `none` |
| `$button-letter-spacing` | `normal` |
| `$button-transition-duration` | `150ms` |

The text color is not a variable. It comes from `$color-pairs`, so `'contrast'` at rest gives `base` text. Font family, size and line height are inherited.

### Card

| Variable | Default |
|---|---|
| `$card-radius` | `0.5rem` |
| `$card-shadow` | `none` |
| `$card-padding` | `spacing(40)` |
| `$card-gap` | `spacing(20)` |
| `$card-title-spacing` | `spacing(40)` |
| `$card-title-hover-color` | `'accent-1'` |

### Menu

| Variable | Default |
|---|---|
| `$menu-color` | `'contrast'` |
| `$menu-padding` | `spacing(20)` |
| `$menu-gap` | `spacing(20)` |
| `$menu-item-padding` | `spacing(20) spacing(40)` |
| `$menu-item-radius` | `0.375rem` |

## How Preset Names Are Built

WordPress puts a hyphen wherever a digit is followed by a letter when it builds custom property names, so a `2xl` slug becomes `--wp--preset--spacing--2-xl`. `wp-slug()` applies the same rule, and every preset function runs slugs through it, so `spacing(2xl)` produces the right name. Slugs where a letter is followed by a digit, like `accent-1` or `h1`, are left alone.

## What Isn't Here

Anything tied to one site's design stays in that site's theme:

- Text color classes (`.has-*-color`). WordPress outputs these for every palette color, and custom colors have none. Background classes are covered by `background-classes()`.
- Decorative mixins such as a 3D button shadow, and image color filters. A filter that recolors an image has to be calculated for each brand color.

## Folder Layout

```
config/index.scss        Forwards every utility. The order is deliberate.
config/_functions.scss
config/_breakpoints.scss
config/_tokens.scss
config/_grid.scss
config/_layout.scss
components/index.scss    Forwards every component.
components/_button.scss
components/_card.scss
components/_menu.scss
```

`config/index.scss` forwards modules in dependency order, because Sass can only configure a module the first time it loads. A new module that another module uses has to be forwarded before it.
