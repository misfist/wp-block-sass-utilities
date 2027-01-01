# wp-block-sass-utilities

[![License: AGPL-3.0-or-later](https://img.shields.io/badge/License-AGPL--3.0--or--later-blue.svg)](https://www.gnu.org/licenses/agpl-3.0)

Sass utilities for WordPress block themes: functions, mixins and variables. Everything is built on the custom properties WordPress generates from `theme.json`, so the package has no colors, sizes or fonts of its own. A theme supplies those, and the package reads them.

It's one part of a theme's SCSS, not the whole of it. The utilities live in `config/`. Ready-made components live separately in `components/`: button, card, menu, form, list, icon, accordion, tooltip, modal and select2. Each one styles base elements or classes when it's loaded, and exposes its mixins for any other selector. A theme loads them only if it wants them.

[A demo of every component](https://misfist.github.io/wp-block-sass-utilities/) is hosted on GitHub Pages.

## What's In It

### Utilities (`config/`)

| Module | Provides |
|---|---|
| Functions | `preset()`, `color()`, `font()`, `font-size()`, `spacing()`, `radius()`, `line-height()`, `custom()`, `custom-color()`, `wp-slug()`, `px-to-rem()`, `grid-width()` |
| Breakpoints | `$breakpoints` map |
| Tokens | `$color-tokens`, `$color-pairs`, `pair()`, `background-classes()` |
| Grid | `$grid-*` variables, `$fluid-padding`, `auto-grid()`, `grid-span()`, `grid-span-classes()`. Emits `.grid`, `.span-col-all`, `.span-col-N` and `.span-row-N` when loaded |
| Layout | `breakpoint()`, `breakpoint-up()`, `breakpoint-between()`, `fullwidth()`, `no-break()` |

### Components (`components/`)

| Module | Emits when loaded | Mixins |
|---|---|---|
| Button | `button`, `input[type="submit"]`, `input[type="button"]`, `input[type="reset"]`, `.button-outline` | `button()`, `button-outline()` |
| Card | `.card`, `.card-title`, `.card-body`, `.card-actions`, `.card-side` | `card()`, `card-title()`, `card-body()`, `card-actions()`, `card-side()` |
| Menu | the `ul` or `ol` inside a `nav`, `ul.menu`, `.menu-horizontal`, `.menu-vertical` | `menu()`, `menu-horizontal()`, `menu-vertical()` |
| Form | `input` (no type, text, email, tel, url, password, search, number), `textarea`, `select`, `label` | `form-field()`, `form-field-sizing()`, `form-select()`, `form-label()` |
| Form choice | `label` that wraps a checkbox or radio, `input[type="checkbox"]`, `input[type="radio"]`, `input[type="checkbox"][role="switch"]` | `form-choice-label()`, `form-choice()`, `form-checkbox()`, `form-radio()`, `form-switch()` |
| Form float label | `label` with a `span` and a field, `.form-float-label` | `form-float-label()` |
| Select2 | `.select2-container.select2-container--default`. Not loaded with the other components | `select2-field()`, `select2-dropdown()` |
| List | `ul`, `ol`, `.no-bullets` | `list()`, `no-bullets()` |
| Icon | `.icon-chevron`, `.icon-plus`, `.icon-minus`, `.icon-check`, `.icon-close`, `.icon-hamburger` | `icon()`, `icon-chevron()`, `icon-plus()`, `icon-minus()`, `icon-check()`, `icon-close()`, `icon-hamburger()` |
| Accordion | `details` | `accordion()` |
| Tooltip | `[data-tooltip]`, `[data-tooltip][data-tooltip-animate]` | `tooltip()`, `tooltip-animated()` |
| Modal | `[popover]`, `.modal-title`, `.modal-body`, `.modal-actions`, `.modal-close` | `modal()`, `modal-title()`, `modal-body()`, `modal-actions()`, `modal-close()` |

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

The components are loaded separately from the utilities. Loading one emits its base styles, and its mixins can be included on any other selector:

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

### How Components Work

Each component does two things.

- **Emits base styles on load.** Loading a component outputs CSS for its base elements or classes, such as `button` for the button and `ul` and `ol` for lists. A theme gets sensible defaults without writing a selector.
- **Exposes its mixins.** The same styles are available as mixins, so they can be applied to other selectors. For example, the button mixin is applied to `button`, and it can be included on a selector like `.wp-block-button__link` too.

Every emitted selector is wrapped in `:where()`, which gives it no specificity. A theme or a plugin overrides any rule with a plain selector.

The exceptions are buttons and menus. A theme's link color is the rule that most often breaks them. A button's text `color` and hover `color` sit outside `:where()`. A menu is built on the plain `ul` and `li > a` inside it, so its rules have real specificity too. A theme's plain `a { color }` or `:where(a)` can't override either one. A theme overrides them with the variables, or with a selector of the same specificity that loads later.

There are two ways to load them:

- **Load all:** `@use 'wp-block-sass-utilities/components';` loads every component in the [components table](#components-components), except Select2.
- **Load one:** `@use 'wp-block-sass-utilities/components/form';` loads only the form. The other components load the same way, such as `components/button`.

Select2 is the exception to load all. Only a site that runs Select2 needs it, so it's loaded on its own, after the form or the components are configured. See [Select2](#select2).

Overrides go in `with (...)` on the first `@use`. The variables hold values, so a theme can pass any CSS value, or a call to one of the package's functions to read another `theme.json` slug:

```scss
@use 'wp-block-sass-utilities/config' as *;
@use 'wp-block-sass-utilities/components/form' with (
	$form-font-size-field: font-size('larger'),
	$form-color-focus: color('accent-2'),
	$form-border-color-field: #8a1c1c
);
```

A mixin can be used on its own selectors:

```scss
@use 'wp-block-sass-utilities/components/list' as *;

.site-nav ul {
	@include no-bullets;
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

The component defaults read these slugs from `settings.color.palette` in `theme.json`:

| Slug | Role |
|---|---|
| `black`, `white` | Fixed colors that every palette includes |
| `base` | Page background |
| `contrast` | Body text, and the main color for buttons and UI |
| `accent-1` through `accent-6` | Highlight colors |

A theme that defines them needs no configuration. A theme that doesn't can still use every function and mixin, and gives the components its own colors through configuration (see below). The component variables hold values, so a theme can pass any CSS color, or use `color()` to read a different slug.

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

The components are configured the same way, on their own `@use`. Their variables hold values, so a theme passes any CSS value, or a call to one of the package's functions, such as `color()`:

```scss
@use 'wp-block-sass-utilities/config' as *;
@use 'wp-block-sass-utilities/components' with (
	$button-background-color: color('accent-1'),
	$button-background-color-hover: color('contrast'),
	$card-radius: custom('radius', 'card')
);
```

Sass allows configuration only once, on the first load of a module. If a theme uses the package in several files, the `with (...)` belongs in one entry file that loads first. Other files then use the package without `with`.

## Variable Reference

### How Variables Are Named

A component variable is named `$family-property-modifiers`. The family is the component, the property is the CSS property it sets, and anything after that narrows it to a part, a state or a type:

| Variable | Family | Property | Modifiers |
|---|---|---|---|
| `$button-background-color` | button | background-color | |
| `$button-background-color-hover` | button | background-color | hover |
| `$card-spacing-title` | card | spacing | title |
| `$form-border-color-field` | form | border-color | field |
| `$form-choice-size-mark-checkbox` | form-choice | size | mark, checkbox |

Because the property comes first, an editor's autocomplete lists every variable for one property together, such as every `$form-background-color-…`. A variable that applies to every part has no modifier. A name with a variant, such as `outline`, or a type, such as `checkbox`, applies to that one only.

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

### Grid Classes and Mixins

Loading the grid emits a `.grid` class and the span classes, so they exist without a theme calling anything. `.grid` is wrapped in `:where()`, like the components.

```html
<div class="grid">
	<div>One</div>
	<div>Two</div>
	<div class="span-col-all">Full width</div>
</div>
```

| Class | Effect |
|---|---|
| `.grid` | `auto-grid()`: columns at least `$grid-min-col` wide, never more than `$grid-columns`. It sets `container-type`, so the number of columns follows the container, not the viewport |
| `.span-col-all` | Spans every column at any width |
| `.span-col-2`, `.span-col-3` | Spans that many columns, once the grid is wide enough to show them |
| `.span-row-2`, `.span-row-3` | Spans that many rows |

A column span applies only inside a container query. A span wider than the number of columns on show would add extra columns and break the layout, so `.span-col-3` stays off until the grid fits three columns. With the defaults that is `18rem × 3 + 2rem × 2`, or 58rem. Row spans have no such limit.

The classes go up to `$grid-columns`. A theme that wants more calls `@include grid-span-classes(4);`, which adds `.span-col-4` and `.span-row-4`.

| Mixin | Purpose |
|---|---|
| `auto-grid($columns, $min-col, $gap)` | The grid on any selector. The values are custom properties (`--columns`, `--min-col`, `--gap`), so a modifier class can change them |
| `grid-span($columns, $rows, $min-col, $gap)` | The span on any selector. `$min-col` and `$gap` should match the grid's, because a container query can't use `var()` |
| `grid-span-classes($max)` | The `.span-*` classes up to `$max` |

### Components

The variables below belong to `components/`, and are configured on `@use 'wp-block-sass-utilities/components'`.

### Button

| Variable | Default |
|---|---|
| `$button-background-color` | `color('contrast')` |
| `$button-color` | `color('base')` |
| `$button-background-color-hover` | `color('accent-1')` |
| `$button-color-hover` | `color('base')` |
| `$button-radius` | `var(--wp--custom--border-radius--pill, 9999px)` |
| `$button-padding` | `spacing(20, 0.5rem) spacing(40, 1.5rem)` |
| `$button-text-transform` | `none` |
| `$button-letter-spacing` | `normal` |
| `$button-transition-duration` | `150ms` |
| `$button-selectors` | `button`, `input[type="submit"]`, `input[type="button"]`, `input[type="reset"]` |
| `$button-background-color-outline` | `transparent` |
| `$button-border-color-outline` | `$button-background-color` |
| `$button-color-outline` | `$button-background-color` |
| `$button-border-width-outline` | `1px` |

The outline variables follow `$button-background-color`, so one override changes both the solid button and the outline. Setting an outline variable makes the outline different. On hover and focus, the outline fills with the hover colors.

Font family, size and line height are inherited.

The text color and hover text color are emitted outside `:where()`, so a theme's link color doesn't override them.

### Card

| Variable | Default |
|---|---|
| `$card-radius` | `radius(large, 0.5rem)` |
| `$card-border-width` | `1px` |
| `$card-border-color` | `color('accent-5')` |
| `$card-shadow` | `none` |
| `$card-padding` | `spacing(40, 1.5rem)` |
| `$card-gap` | `spacing(20, 0.5rem)` |
| `$card-spacing-title` | `spacing(40, 1.5rem)` |
| `$card-color-title-hover` | `color('accent-1')` |

### Menu

A menu is a list of links. The list inside any `nav` is a menu, and a `ul` or `ol` with the `menu` class is one too. It's a row by default, and wraps if there isn't room. The list loses its markers, indent and margin.

```html
<nav>
	<ul>
		<li><a href="/">Home</a></li>
		<li><a href="/about/" class="active">About</a></li>
	</ul>
</nav>

<ul class="menu menu-vertical">
	<li><a href="/">Home</a></li>
	<li><a href="/about/" class="active">About</a></li>
</ul>
```

`menu-vertical` makes it a column, and `menu-horizontal` makes it a row again where something else has made it vertical. The class goes on the list, or on the `nav` that holds it. The items are the `a`, `button` or `[role="link"]` directly inside each `li`, and the `active` class marks the current one.

| Variable | Default |
|---|---|
| `$menu-color` | `color('contrast')`, the item text |
| `$menu-color-active` | `color('base')`, the active item text |
| `$menu-background-color` | `color('base')` |
| `$menu-background-color-hover` | `color-mix(in srgb, color('contrast') 10%, transparent)`, a hovered or focused item |
| `$menu-background-color-active` | `color('contrast')`, the active item |
| `$menu-padding` | `spacing(20, 0.5rem)`, around the whole menu |
| `$menu-gap` | `spacing(20, 0.5rem)`, between items and between the parts of an item |
| `$menu-padding-item` | `spacing(20, 0.5rem) spacing(40, 1.5rem)` |
| `$menu-radius-item` | `radius(medium, 0.25rem)` |
| `$menu-selectors-item` | `li > :where(a, button, [role='link'])` |

The menu's rules are built on the plain `ul` and `li > a`, so they have real specificity. A theme's link color and the list component's `ul` rule don't override them.

A `with (...)` override changes every menu on the page. A single menu that needs other colors is styled with ordinary rules on its own selector.

### Form

The defaults read `theme.json`, using the slugs from `block-starter`. A theme can override any of them with other slugs, through `color()`, `font()` and the other functions, or with any CSS value.

| Variable | Default |
|---|---|
| `$form-font-family-field` | `font('body')` |
| `$form-font-size-field` | `font-size('normal')` |
| `$form-line-height-field` | `line-height('normal')`, from `settings.custom.line-height` |
| `$form-font-weight-field` | `normal` |
| `$form-background-color-field` | `color('base')` |
| `$form-color-field` | `color('contrast')` |
| `$form-border-width-field` | `1px` |
| `$form-border-color-field` | `color('contrast')` |
| `$form-radius-field` | `radius(medium, 0.25rem)` |
| `$form-padding-field` | `spacing(20, 0.5rem) spacing(30, 1rem)` |
| `$form-color-focus` | `color('accent-1')` |
| `$form-width-focus` | `2px` |
| `$form-min-width` | `5em` |
| `$form-arrow-select` | `$icon-chevron` |
| `$form-size-arrow-select` | `1em` |
| `$form-offset-arrow-select` | `spacing(30, 1rem)` |
| `$form-opacity-placeholder` | `0.6` |
| `$form-font-family-label` | `font('body')` |
| `$form-font-size-label` | `font-size('normal')` |
| `$form-line-height-label` | `line-height('normal')` |
| `$form-font-weight-label` | `600` |
| `$form-color-label` | `color('contrast')` |
| `$form-spacing-label` | `spacing(20, 0.5rem)` |
| `$form-selectors-field` | The field types listed in the Components table |

Fields share one font, line height, padding and border, so their height comes out the same and there's no fixed height. Fields are `width: 100%` and fill their container. A number field is the exception: it sizes itself to its value with `field-sizing: content`, and `$form-min-width` keeps an empty one from collapsing. A browser without `field-sizing` shows the normal width.

A `select` drops the browser's own arrow so its height matches the other fields, and draws `$form-arrow-select` instead. The arrow is a background image, so it stays black and can't follow the text color. Checkbox, radio, file, range and color inputs aren't covered by the form, because they have a different shape. Checkbox and radio are covered by the form choice below.

### Form Choice

Checkboxes, radios and switches, drawn with CSS instead of the browser's controls. The `label` wraps the input, so the label text is clickable and no `for` is needed. A checkbox's mark comes from the icon component. A switch is a checkbox with `role="switch"`.

```html
<label><input type="checkbox"> Remember me</label>
<label><input type="radio" name="size" value="small"> Small</label>
<label><input type="checkbox" role="switch"> Notifications</label>
```

A checkbox can also be indeterminate, which shows a minus. A radio's checked state thickens its border into a ring. Invalid styling isn't included.

| Variable | Default |
|---|---|
| `$form-choice-size` | `1.25em` |
| `$form-choice-border-width` | `1px` |
| `$form-choice-border-color` | `color('contrast')` |
| `$form-choice-background-color` | `color('base')` |
| `$form-choice-background-color-checked` | `color('accent-1')` |
| `$form-choice-color` | `color('base')`, the color of the mark |
| `$form-choice-radius-checkbox` | `radius(small, 0.125rem)` |
| `$form-choice-size-mark-checkbox` | `0.75em` |
| `$form-choice-ring-radio` | `0.35em` |
| `$form-choice-gap` | `spacing(20, 0.5rem)` |
| `$form-choice-color-focus` | `$form-color-focus` |
| `$form-choice-width-focus` | `$form-width-focus` |
| `$form-choice-opacity-disabled` | `0.5` |
| `$form-choice-width-switch` | `2.25em` |
| `$form-choice-background-color-switch` | `color('accent-5')` |
| `$form-choice-background-color-knob-switch` | `color('white')` |
| `$form-choice-radius-switch` | `var(--wp--custom--border-radius--pill, 9999px)` |
| `$form-choice-duration-switch` | `100ms` |

### Form Float Label

A float label sits inside an empty field and floats to the top when the field is focused or has a value. It needs no JavaScript. The markup is a `label` that wraps a `span` with the text and a field. The field needs a non-empty `placeholder`, and no `for` is needed. The `.form-float-label` class gives the same look to any wrapper.

| Variable | Default |
|---|---|
| `$form-size-float-label` | `75%` |
| `$form-opacity-float-label` | `75%` |
| `$form-opacity-float-label-resting` | `50%` |
| `$form-padding-inline-float-label` | `calc(spacing(30, 1rem) + 1px)` |
| `$form-padding-block-float-label` | `spacing(10, 0.25rem)` |
| `$form-padding-block-float-label-resting` | `spacing(30, 0.75rem)` |
| `$form-padding-block-float-label-field` | `spacing(40, 1.125rem) spacing(10, 0.375rem)` |
| `$form-duration-float-label` | `250ms` |
| `$form-selectors-float-label` | A `label` with a `span` and a field, and `.form-float-label` |

Loading it loads the form first, so its rules come after the form's label rule.

### Select2

Styles Select2 and SelectWoo, WooCommerce's fork of it, to match the form fields. Most of the look comes from the form component, so a theme that has configured the form has configured this too. It isn't forwarded by `components/index.scss`, so it's loaded on its own, after the form or the components are configured:

```scss
@use 'wp-block-sass-utilities/components' with (
	$form-color-focus: color('accent-2')
);
@use 'wp-block-sass-utilities/components/select2';
```

It doesn't use `:where()` like the other components. Select2's own stylesheet has real specificity, so its selectors repeat the container class to outrank it. Select2 adds the open list to the end of `<body>`, outside the field's own container, so the rules are emitted at the top level.

`select2-field()` styles the field, for a single and a multiple select, and `select2-dropdown()` styles the open list and its search field. Both are included on `.select2-container.select2-container--default` when the component is loaded, and can be included on another Select2 container.

| Variable | Default |
|---|---|
| `$select2-size-arrow` | `$form-size-arrow-select` |
| `$select2-offset-arrow` | `$form-offset-arrow-select` |
| `$select2-opacity-disabled` | `0.5` |
| `$select2-background-color-chip` | `color-mix(in srgb, color('contrast') 10%, transparent)` |
| `$select2-color-chip` | `$form-color-field` |
| `$select2-radius-chip` | `radius(small, 0.125rem)` |
| `$select2-padding-chip` | `0 spacing(20, 0.5rem)` |
| `$select2-gap-chip` | `spacing(10, 0.25rem)` |
| `$select2-z-index-dropdown` | `1051` |
| `$select2-padding-search` | `spacing(20, 0.5rem)` |
| `$select2-padding-option` | `$form-padding-field` |
| `$select2-background-color-option-highlighted` | `color('contrast')` |
| `$select2-color-option-highlighted` | `color('base')` |
| `$select2-background-color-option-selected` | `$select2-background-color-chip` |

The chips are the selected items in a multiple select. With no vertical padding, a field with one row of chips is the same height as the other fields. The input inside a multiple select, where a new item is typed, has the form look removed, so it doesn't show as a box inside the field.

### List

| Variable | Default |
|---|---|
| `$list-indent` | `1.25em`, applied as `padding-inline-start` so it flips in right-to-left languages |
| `$list-margin` | `0` |
| `$list-spacing-item` | `0.25em` |
| `$list-color-marker` | `null`, so markers keep the text color |

The browser's default indent of 40px and margin of 1em are too much, so the defaults are smaller. `no-bullets()` and the `.no-bullets` class remove the marker, the indent and the margin.

A list is a flex column, and `$list-spacing-item` is its `gap`. The gap sits between items only, never before the first or after the last. A list that is turned into a row with `flex-direction: row` gets the same gap sideways, so a horizontal list needs no extra spacing rules. Items fill the width of the list, and `align-self` or `align-items` makes one narrower.

### Icon

Each icon is a small SVG embedded as a data URI, used as a mask over a block that takes the text color. An icon follows the text color and scales with the font size, and the package needs no image files.

```html
<span class="icon-chevron" aria-hidden="true"></span>
```

| Variable | Default |
|---|---|
| `$icon-size` | `1em` |
| `$icon-chevron` | An SVG chevron pointing down |
| `$icon-plus` | An SVG plus |
| `$icon-minus` | An SVG minus |
| `$icon-check` | An SVG check mark |
| `$icon-close` | An SVG X |
| `$icon-hamburger` | An SVG of three horizontal lines |

A theme replaces an icon by overriding its variable with another `url()` of an SVG. Only the shape counts, because it is used as a mask. The `icon($image)` mixin takes any SVG `url()`, so a theme can make its own icon classes. Icons are decorative, so `aria-hidden="true"` hides one from assistive technology.

### Accordion

The accordion is a native `details` element with a `summary`, and the content in one element after it. It needs no JavaScript. The summary shows a plus when closed and a minus when open, from the icon component.

```html
<details>
	<summary>Question</summary>
	<div>Answer</div>
</details>
```

It styles every `details` element on the page. The summary inherits its font from the surrounding text, so a theme sets the font there.

| Variable | Default |
|---|---|
| `$accordion-border-width` | `1px` |
| `$accordion-border-color` | `color('contrast')` |
| `$accordion-padding-summary` | `spacing(30, 1rem) spacing(40, 1.5rem)` |
| `$accordion-font-weight-summary` | `600` |
| `$accordion-color-summary-hover` | `color('accent-1')` |
| `$accordion-gap` | `spacing(20, 0.5rem)` |
| `$accordion-padding-content` | `spacing(30, 1rem) spacing(40, 1.5rem)` |

### Tooltip

Any element with a `data-tooltip` attribute shows a tooltip on hover and on keyboard focus. It needs no JavaScript. The `data-placement` attribute sets the side: `top` (the default), `bottom`, `left` or `right`. Adding `data-tooltip-animate` makes it slide in.

```html
<button data-tooltip="Save changes" data-placement="bottom" data-tooltip-animate>Save</button>
```

The label is the `::before` pseudo-element and the arrow is the `::after` one, so an element that can't have pseudo-elements, such as an `input`, can't have a tooltip. A wrapper element with the attribute works for those.

| Variable | Default |
|---|---|
| `$tooltip-background-color` | `color-mix(in srgb, color('contrast') 80%, transparent)`, so the page shows through a little |
| `$tooltip-color` | `color('base')` |
| `$tooltip-radius` | `radius(medium, 0.25rem)` |
| `$tooltip-padding` | `spacing(20, 0.5rem) spacing(30, 1rem)` |
| `$tooltip-font-size` | `font-size('small')` |
| `$tooltip-size-arrow` | `5px`, also the gap between the tooltip and its element. A whole number of pixels, because browsers round a border width down and a fractional size leaves a gap between the arrow and the label |
| `$tooltip-z-index` | `99` |
| `$tooltip-distance-animation` | `0.25rem` |
| `$tooltip-duration-animation` | `200ms` |

### Modal

The modal is any element with the `popover` attribute, using the browser's Popover API. A button with `popovertarget` opens it, and the Esc key or a click outside closes it. A button with `popovertargetaction="hide"` closes it too. It needs no JavaScript. Its parts use the same names as the card's, with their own variables, so a theme can style cards and modals differently or match them.

```html
<button type="button" popovertarget="my-modal">Open</button>

<dialog id="my-modal" popover>
	<button type="button" class="modal-close" popovertarget="my-modal" popovertargetaction="hide" aria-label="Close"></button>
	<div class="modal-body">
		<h2 class="modal-title">Title</h2>
		<p>Content</p>
		<div class="modal-actions">
			<button type="button" popovertarget="my-modal" popovertargetaction="hide">Close</button>
		</div>
	</div>
</dialog>
```

It styles every element with a `popover` attribute. The flex layout applies only while it's open, so a closed one stays hidden. The actions row aligns to the end. `.modal-close` is an X button in the top corner, drawn with the close icon, and follows the text direction.

A popover doesn't trap focus and doesn't make the page behind it inert, which a `dialog` opened with `showModal()` does. The `dialog` element works with the `popover` attribute, as above, and so does a `div`. The older `dialog` version of the modal is kept in comments at the bottom of `components/_modal.scss`.

| Variable | Default |
|---|---|
| `$modal-background-color` | `color('base')` |
| `$modal-color` | `color('contrast')` |
| `$modal-radius` | `radius(large, 0.5rem)` |
| `$modal-shadow` | `none` |
| `$modal-max-width` | `32rem`, up to the width of the screen |
| `$modal-padding` | `spacing(40, 1.5rem)` |
| `$modal-gap` | `spacing(20, 0.5rem)` |
| `$modal-spacing-title` | `spacing(40, 1.5rem)` |
| `$modal-background-color-backdrop` | `rgb(0 0 0 / 0.5)` |
| `$modal-size-close` | `1.5rem` |
| `$modal-color-close` | `$modal-color` |
| `$modal-color-close-hover` | `color('accent-1')` |
| `$modal-offset-close` | `spacing(30, 1rem)` |

## Fallbacks

`spacing()`, `radius()` and `line-height()` take an optional second argument, a fallback value:

```scss
spacing(10);          // var(--wp--preset--spacing--10)
spacing(10, 0.25rem); // var(--wp--preset--spacing--10, 0.25rem)
line-height('small', 1.2); // var(--wp--custom--line-height--small, 1.2)
```

The value of `spacing(10, 0.25rem)` is decided in the browser, in this order:

1. **The theme defines the size.** If `theme.json` has a spacing size with the slug `10`, WordPress outputs `--wp--preset--spacing--10`, and the browser uses its value. The fallback is ignored, even when the two values differ.
2. **The theme doesn't define it.** The custom property doesn't exist, so the browser uses the fallback, `0.25rem`.

The fallback is not a default for the theme. It's only what the browser uses when the theme has nothing at that slug. Sass can't know what a theme defines, so the choice happens when the page loads, not when the stylesheet compiles.

Without a fallback, a slug the theme doesn't define makes the whole declaration invalid, and the browser ignores the property. A slug that is misspelled behaves the same way, and with a fallback it quietly uses the fallback instead.

All the component defaults for spacing and radius carry a fallback, so they look right in a theme that doesn't define the same slugs. `radius()` works the same way, reading `--wp--preset--border-radius--{slug}` from `settings.border.radiusSizes`.

`color()` has its own fallback, which is not a second argument. It falls back to a custom color with the same slug. See [Palette and Custom Colors](#palette-and-custom-colors).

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
components/_form.scss
components/_form-choice.scss
components/_form-float-label.scss
components/_select2.scss  Not forwarded by components/index.scss. Loaded on its own.
components/_list.scss
components/_icon.scss
components/_accordion.scss
components/_tooltip.scss
components/_modal.scss
```

`config/index.scss` forwards modules in dependency order, because Sass can only configure a module the first time it loads. A new module that another module uses has to be forwarded before it.
