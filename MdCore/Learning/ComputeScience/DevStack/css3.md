## **7.1. Introduction to CSS**

**CSS (Cascading Style Sheets)** is the language used to describe how structured documents, primarily HTML, should be presented.

CSS controls:

- Colors, backgrounds, and borders.
- Fonts, text sizes, and typography.
- Spacing and dimensions.
- Element positioning.
- Page and component layouts.
- Responsive behavior.
- Transitions and animations.
- Visual states and interaction feedback.
- Print presentation.
- Themes and design systems.

HTML describes what content means; CSS describes how that content is presented.

### **7.1.1. CSS3 and the modern CSS standard**

The term *CSS3* is commonly used, but modern CSS does not have one single, monolithic CSS3 specification. CSS evolved into independent modules, each addressing a particular part of the language.

Examples include:

| CSS module                | Responsibility                             |
| ------------------------- | ------------------------------------------ |
| CSS Syntax                | Parsing CSS                                |
| Selectors                 | Selecting elements                         |
| Cascading and Inheritance | Resolving conflicting declarations         |
| Box Model                 | Element dimensions and spacing             |
| Flexbox                   | One-dimensional layout                     |
| Grid Layout               | Two-dimensional layout                     |
| Media Queries             | Adapting to device and viewport conditions |
| Container Queries         | Adapting components to their containers    |
| Transforms                | Geometric transformations                  |
| Animations                | Time-based visual changes                  |
| Color                     | Color values and color spaces              |
| Fonts                     | Font selection and rendering               |

The W3C's **CSS Snapshot 2026**, published as a Group Note on June 22, 2026, summarizes the specifications considered stable enough to represent CSS as of 2026. It is important to distinguish specification stability from actual browser support: a standardized feature still needs compatibility testing against the browsers your application supports.;

**Primary references:** [W3C CSS Snapshot 2026](https://www.w3.org/TR/css/?utm_source=chatgpt.com) · [CSS Working Group — Current Work](https://www.w3.org/Style/CSS/current-work.en?utm_source=chatgpt.com)

### **7.1.2. How CSS participates in browser rendering**

**HTML**

Document structure

**CSS**

Presentation rules

**DOM + CSSOM**

Document and style representations

**Style calculation and layout**

**Paint and compositing**

**Rendered interface**

This is a simplified rendering model. Browsers can interleave resource loading, style calculation, scripting, and rendering.

### **7.1.3. A first CSS example**

HTML:

```html
<main class="dashboard">
    <h1>Payment Dashboard</h1>

    <section class="summary-card">
        <h2>Transactions</h2>
        <p class="summary-value">1,250</p>
        <span class="status-success">Operational</span>
    </section>
</main>
```

CSS:

```css
.dashboard {
    max-width: 1200px;
    margin-inline: auto;
    padding: 2rem;
}

.dashboard h1 {
    font-size: 2rem;
    color: #172033;
}

.summary-card {
    padding: 1.5rem;
    border: 1px solid #dce2ea;
    border-radius: 0.75rem;
    background: #ffffff;
}

.summary-value {
    font-size: 2.5rem;
    font-weight: 700;
}

.status-success {
    color: #087443;
}
```

The CSS consists of rules. Each rule contains a selector and a declaration block.

## **7.2. CSS syntax and fundamental concepts**

### **7.2.1. CSS rule structure**

General syntax:

```css
selector {
    property: value;
    property: value;
}
```

Example:

```css
h1 {
    color: navy;
    font-size: 2rem;
    font-weight: 700;
}
```

Components:

| Component         | Example        | Meaning                       |
| ----------------- | -------------- | ----------------------------- |
| Selector          | `h1`           | Identifies target elements    |
| Declaration block | `{ ... }`      | Contains declarations         |
| Property          | `color`        | Identifies the characteristic |
| Value             | `navy`         | Specifies the setting         |
| Declaration       | `color: navy;` | Property-value pair           |

Multiple declarations can be placed inside one rule.

### **7.2.2. CSS comments**

```css
/* Global typography */

body {
    font-family: Arial, sans-serif;
}

/*
 * Dashboard cards
 * Shared component styles
 */
.card {
    border-radius: 0.75rem;
}
```

CSS comments are not rendered.

### **7.2.3. Applying CSS to HTML**

There are three common methods.

**Inline CSS**

```html
<p style="color: red; font-weight: bold;">
    Important message
</p>
```

Inline styles are useful for certain dynamically generated style values, but should not be the normal styling strategy for an application.

**Internal CSS**

```html
<head>
    <style>
        body {
            font-family: Arial, sans-serif;
        }
    </style>
</head>
```

Useful for small standalone documents, examples, or isolated prototypes.

**External CSS**

```html
<head>
    <link rel="stylesheet" href="/assets/styles.css">
</head>
```

External stylesheets are the preferred default for maintainable websites and applications because styles can be shared, organized, cached, tested, and version-controlled independently.

### **7.2.4. CSS imports**

```css
@import url("./components/buttons.css");
```

`@import` loads another stylesheet.

Although useful in some architectures, extensive chains of imports can complicate loading and dependency management. For many production projects, use a build system or explicit stylesheet organization to manage dependencies.

### **7.2.5. At-rules**

CSS at-rules begin with `@` and introduce additional language behavior.

| At-rule      | Purpose                          |
| ------------ | -------------------------------- |
| `@import`    | Import stylesheets               |
| `@media`     | Apply conditional styles         |
| `@supports`  | Test CSS feature support         |
| `@container` | Apply container-dependent styles |
| `@font-face` | Declare custom fonts             |
| `@keyframes` | Define animation steps           |
| `@layer`     | Create cascade layers            |
| `@scope`     | Scope selectors                  |
| `@page`      | Define paged-media styles        |
| `@property`  | Register custom properties       |

Example:

```css
@media (max-width: 700px) {
    .dashboard {
        padding: 1rem;
    }
}
```

This rule applies when the viewport is at most 700 CSS pixels wide.

## **7.3. CSS selectors**

Selectors identify which HTML elements should receive a set of declarations.

Understanding selectors is fundamental because selector design affects maintainability, specificity, and the complexity of an application stylesheet.

### **7.3.1. Basic selectors**

| Selector  | Example      | Target                       |
| --------- | ------------ | ---------------------------- |
| Universal | `*`          | All elements                 |
| Type      | `p`          | All paragraphs               |
| Class     | `.card`      | Elements with class `card`   |
| ID        | `#header`    | Element with ID `header`     |
| Attribute | `[disabled]` | Elements with that attribute |
| Grouping  | `h1, h2, h3` | Any listed element           |

Examples:

```css
/* Universal selector */
* {
    box-sizing: border-box;
}

/* Type selector */
p {
    line-height: 1.6;
}

/* Class selector */
.merchant-card {
    padding: 1rem;
}

/* ID selector */
#main-content {
    max-width: 1200px;
}

/* Attribute selector */
input[required] {
    border-left: 3px solid red;
}

/* Grouping selector */
h1,
h2,
h3 {
    font-family: system-ui, sans-serif;
}
```

**Best practice:** Prefer classes for reusable styling. Avoid depending heavily on ID selectors, which are difficult to override cleanly because of their specificity.

### **7.3.2. Combinators**

Combinators express relationships between elements.

| Combinator | Meaning                       |
| ---------- | ----------------------------- |
| `A B`      | Descendant of A               |
| `A > B`    | Direct child of A             |
| `A + B`    | Immediately following sibling |
| `A ~ B`    | Subsequent sibling            |

Examples:

```css
/* All paragraphs inside main */
main p {
    color: #333;
}

/* Direct child cards */
.dashboard > .card {
    padding: 1rem;
}

/* First paragraph immediately after heading */
h2 + p {
    margin-top: 0;
}

/* All sibling inputs after the first */
input ~ input {
    margin-top: 0.75rem;
}
```

Prefer selectors that reflect meaningful component structure. Extremely long descendant chains can tightly couple CSS to the exact HTML hierarchy.

### **7.3.3. Attribute selectors**

Attribute selectors support matching by attribute presence and value.

```css
/* Attribute exists */
input[required] {
    border-color: red;
}

/* Exact value */
input[type="email"] {
    width: 100%;
}

/* Starts with */
a[href^="https://"] {
    text-decoration: underline;
}

/* Ends with */
a[href$=".pdf"] {
    font-weight: bold;
}

/* Contains */
[class*="status"] {
    font-weight: 600;
}

/* Contains a whitespace-separated word */
[class~="active"] {
    outline: 1px solid currentColor;
}
```

They are useful for styling native controls and elements based on semantic attributes.

### **7.3.4. Pseudo-classes**

A pseudo-class selects an element based on its state, relationship, or condition.

Common examples:

| Pseudo-class     | Purpose                                                   |
| ---------------- | --------------------------------------------------------- |
| `:hover`         | Pointer hovering                                          |
| `:focus`         | Element has focus                                         |
| `:focus-visible` | Focus indication appropriate for the interaction modality |
| `:active`        | Element is being activated                                |
| `:checked`       | Selected checkbox/radio                                   |
| `:disabled`      | Disabled control                                          |
| `:enabled`       | Enabled control                                           |
| `:required`      | Required field                                            |
| `:valid`         | Valid form control                                        |
| `:invalid`       | Invalid form control                                      |
| `:first-child`   | First child                                               |
| `:last-child`    | Last child                                                |
| `:nth-child()`   | Position-based selection                                  |
| `:not()`         | Excludes a selector                                       |
| `:is()`          | Matches any selector in a list                            |
| `:where()`       | Like `:is()`, but with zero specificity                   |
| `:has()`         | Selects based on matching descendants or related elements |
| `:root`          | Root element                                              |
| `:empty`         | Element with no children                                  |
| `:target`        | Element targeted by the URL fragment                      |

Examples:

```css
button:hover {
    background-color: #1d4ed8;
}

button:focus-visible {
    outline: 3px solid #2563eb;
    outline-offset: 3px;
}

input:invalid {
    border-color: #dc2626;
}

input:disabled {
    opacity: 0.5;
}

tr:nth-child(even) {
    background-color: #f8fafc;
}
```

### **7.3.5. Advanced pseudo-classes**

`:is()` reduces repetitive selector lists:

```css
:is(h1, h2, h3, h4) {
    font-family: system-ui, sans-serif;
}
```

`:where()` is useful for low-specificity defaults:

```css
:where(header, main, footer) a {
    color: inherit;
}
```

`:not()` excludes elements:

```css
button:not(:disabled) {
    cursor: pointer;
}
```

`:has()` selects an element according to its related content:

```css
.form-group:has(input:invalid) {
    border-left: 3px solid #dc2626;
}
```

It can also select a card that contains an image:

```css
.card:has(img) {
    display: grid;
}
```

These relational selectors are powerful, but do not make selectors unnecessarily complex. Test them against your supported browser set.;

### **7.3.6. Pseudo-elements**

Pseudo-elements target a specific part of an element or create generated content.

| Pseudo-element   | Purpose                                      |
| ---------------- | -------------------------------------------- |
| `::before`       | Generated content before content             |
| `::after`        | Generated content after content              |
| `::first-letter` | First letter                                 |
| `::first-line`   | First line                                   |
| `::selection`    | Selected text                                |
| `::placeholder`  | Placeholder text                             |
| `::marker`       | List marker                                  |
| `::backdrop`     | Backdrop behind a modal or top-layer element |

Example:

```css
.required-label::after {
    content: " *";
    color: #dc2626;
}

button::before {
    content: "→";
    margin-right: 0.5rem;
}
```

Generated content should be used for decoration or non-essential visual enhancements. Do not use it as the only way to communicate important information.

## **7.4. The cascade, specificity, and inheritance**

The word *cascading* is central to CSS.

Multiple CSS rules can target the same element and property. CSS needs a deterministic algorithm to decide which value is applied.

The cascade considers declaration relevance, origin and importance, cascade layers, specificity, scoping proximity, and source order.;


### **7.4.1. Source order**

Consider:

```css
p {
    color: red;
}

p {
    color: blue;
}
```

Both selectors have equal specificity and importance. The later declaration wins, so the paragraph is blue.

### **7.4.2. Specificity**

Specificity is the relative weight of a selector when competing declarations are otherwise at the same relevant cascade priority.

A useful conceptual notation is:

\\[ (A, B, C) \\]

Where:

- \\(A\\): ID selectors.
- \\(B\\): Class selectors, attribute selectors, and most pseudo-classes.
- \\(C\\): Type selectors and pseudo-elements.

Examples:

| Selector         | Specificity |
| ---------------- | ----------- |
| `p`              | (0,0,1)     |
| `.card`          | (0,1,0)     |
| `#header`        | (1,0,0)     |
| `main .card`     | (0,1,1)     |
| `#app .card p`   | (1,1,1)     |
| `button:hover`   | (0,1,1)     |
| `button::before` | (0,0,2)     |

The comparison is lexicographical: ID weight is considered before class weight, which is considered before type weight.

A class count does not overcome a greater ID count.

### **7.4.3. Specificity example**

```css
p {
    color: black;
}

.message {
    color: green;
}

#notice {
    color: red;
}
```

HTML:

```html
<p id="notice" class="message">
    System maintenance
</p>
```

The paragraph is red because the ID selector has greater specificity than the class and type selectors, assuming the declarations have the same cascade priority.

### **7.4.4. The;**`!important`**;declaration**

```css
.status {
    color: green !important;
}
```

`!important` changes cascade priority.

It can be needed in limited situations, such as integrating with styles that cannot otherwise be modified or creating certain accessibility overrides.

However, widespread use creates difficult-to-debug styling conflicts.

Avoid using it as a substitute for understanding the cascade.

### **7.4.5. Cascade origins**

Declarations can come from different origins:

- User-agent styles (browser defaults).
- User styles.
- Author styles (your application).
- Animation and transition declarations.

The priority also differs between normal and important declarations.

For ordinary application development, the most useful lesson is that selector specificity is not the first factor in every conflict. Origin, importance, and layer precedence are evaluated before specificity.

### **7.4.6. Cascade layers**

Cascade layers provide explicit control over groups of styles.

Declare the order:

```css
@layer reset, base, components, utilities, overrides;
```

Add styles to layers:

```css
@layer base {
    body {
        margin: 0;
        font-family: system-ui, sans-serif;
    }
}

@layer components {
    .button {
        padding: 0.75rem 1rem;
        border-radius: 0.5rem;
    }
}

@layer utilities {
    .text-center {
        text-align: center;
    }
}
```

For normal author declarations, later layers have higher precedence than earlier layers. Unlayered normal author declarations take precedence over layered normal author declarations.

For important declarations, the order of layer precedence is reversed.

This makes layers useful for integrating third-party styles and organizing an application without continually increasing selector specificity.;

A possible architecture:

```
@layer reset, tokens, base, layout, components, utilities;
```

### **7.4.7. Inheritance**

Some CSS properties are inherited by default.

Common inherited properties:

- `color`
- `font-family`
- `font-size`
- `font-weight`
- `line-height`
- `visibility`

Many layout and box properties are not inherited:

- `margin`
- `padding`
- `border`
- `width`
- `height`
- `display`

Example:

```css
body {
    color: #1e293b;
    font-family: system-ui, sans-serif;
    line-height: 1.6;
}
```

Text descendants generally inherit these properties unless overridden.

### **7.4.8. CSS-wide keywords**

| Keyword        | Meaning                                              |
| -------------- | ---------------------------------------------------- |
| `inherit`      | Use inherited value from parent                      |
| `initial`      | Use property's initial value                         |
| `unset`        | Inherit if normally inherited; otherwise initial     |
| `revert`       | Revert to the value from a lower cascade origin      |
| `revert-layer` | Revert the declaration for the current cascade layer |

Example:

```css
button {
    font: inherit;
    color: inherit;
}
```

This is a common way to make native controls follow the surrounding typography and color.

## **7.5. The CSS box model**

Every element participating in CSS layout is represented through boxes.

Understanding the box model is essential for dimensions, spacing, responsive layout, alignment, and debugging.

### **7.5.1. Box model structure**

**Margin**

**Border**

**Padding**

**Content**

Text, image, or child content

The four box-model regions, from outside to inside.

The four components are:

1. Content.
2. Padding.
3. Border.
4. Margin.

### **7.5.2. Content-box**

The default box-sizing model is `content-box`.

```css
.card {
    width: 300px;
    padding: 20px;
    border: 2px solid black;
}
```

The resulting width is:

\\[ 300 + 20 + 20 + 2 + 2 = 344\text{px} \\]

The declared width covers only the content area.

### **7.5.3. Border-box**

With `border-box`, the declared width includes content, padding, and border.

```css
.card {
    box-sizing: border-box;
    width: 300px;
    padding: 20px;
    border: 2px solid black;
}
```

The total border-box width remains 300px.

A widely used global reset is:

```css
*,
*::before,
*::after {
    box-sizing: border-box;
}
```

This makes dimension calculations more predictable.

### **7.5.4. Width and height**

```css
.card {
    width: 400px;
    height: 250px;
}
```

Other relevant properties:

```css
.card {
    min-width: 250px;
    max-width: 100%;
    min-height: 150px;
    max-height: 500px;
}
```

Avoid setting fixed widths everywhere. Responsive components usually benefit from `max-width`, intrinsic sizing, and flexible tracks.

### **7.5.5. Padding**

Padding creates internal space between the content and border.

```css
.card {
    padding: 1rem;
}
```

Individual sides:

```css
.card {
    padding-top: 1rem;
    padding-right: 1.5rem;
    padding-bottom: 1rem;
    padding-left: 1.5rem;
}
```

Shorthand:

```css
.card {
    padding: 1rem 1.5rem;
}
```

The two-value form means vertical then horizontal padding.

### **7.5.6. Margin**

Margin controls external spacing.

```css
.card {
    margin: 1rem;
}
```

Center a fixed or maximum-width block:

```css
.container {
    max-width: 1200px;
    margin-inline: auto;
}
```

### **7.5.7. Margin collapsing**

Adjacent vertical margins of block elements in normal flow may collapse.

Example:

```css
h2 {
    margin-bottom: 20px;
}

p {
    margin-top: 30px;
}
```

The resulting gap is commonly 30px rather than 50px, subject to the applicable margin-collapsing rules.

Margins do not collapse in the same way in Flexbox or Grid containers.

When spacing is difficult to reason about, use parent `gap` with Flexbox or Grid where appropriate.

### **7.5.8. Border**

```css
.card {
    border: 1px solid #dce2ea;
}
```

Individual control:

```css
.card {
    border-width: 1px;
    border-style: solid;
    border-color: #dce2ea;
}
```

### **7.5.9. Border radius**

```css
.card {
    border-radius: 0.75rem;
}
```

Individual corners:

```css
.card {
    border-top-left-radius: 1rem;
    border-bottom-right-radius: 1rem;
}
```

### **7.5.10. Overflow**

The `overflow` property controls what happens when content exceeds the available box area.

```css
.container {
    overflow: auto;
}
```

Common values:

| Value     | Behavior                                       |
| --------- | ---------------------------------------------- |
| `visible` | Content may extend outside                     |
| `hidden`  | Overflow is clipped                            |
| `clip`    | Clips without creating a scroll container      |
| `scroll`  | Provides scrollbars                            |
| `auto`    | Browser determines whether scrolling is needed |

For a transaction table:

```css
.table-container {
    max-width: 100%;
    overflow-x: auto;
}
```

This allows horizontal scrolling on narrow screens rather than forcing the entire page to become wider than its viewport.

## **7.6. CSS units and measurements**

CSS supports multiple units. Choosing the correct unit is central to responsive and accessible design.

### **7.6.1. Absolute units**

| Unit | Meaning    |
| ---- | ---------- |
| `px` | CSS pixel  |
| `cm` | Centimeter |
| `mm` | Millimeter |
| `in` | Inch       |
| `pt` | Point      |
| `pc` | Pica       |

The CSS pixel is a reference unit; it should not be assumed to equal one physical screen pixel on every device.

Use `px` where fixed precision is appropriate, such as thin borders.

### **7.6.2. Relative units**

| Unit  | Relative to                                                                      |
| ----- | -------------------------------------------------------------------------------- |
| `em`  | Font size of the relevant element or inherited context depending on the property |
| `rem` | Root element font size                                                           |
| `%`   | Property-dependent reference                                                     |
| `vw`  | 1% of viewport width                                                             |
| `vh`  | 1% of viewport height                                                            |
| `vi`  | 1% of viewport inline dimension                                                  |
| `vb`  | 1% of viewport block dimension                                                   |
| `ch`  | Width of the `0` glyph                                                           |
| `ex`  | x-height of the font                                                             |
| `lh`  | Line height of the element                                                       |
| `rlh` | Root line height                                                                 |

Examples:

```css
html {
    font-size: 16px;
}

.page {
    padding: 2rem;
}

.card {
    width: 80%;
}

.title {
    font-size: 2em;
}
```

### **7.6.3. Viewport units**

Newer viewport units help account for mobile browser interface behavior.

| Unit group   | Meaning                     |
| ------------ | --------------------------- |
| `svh`, `svw` | Small viewport dimensions   |
| `lvh`, `lvw` | Large viewport dimensions   |
| `dvh`, `dvw` | Dynamic viewport dimensions |

For example:

```css
.app-shell {
    min-height: 100dvh;
}
```

`100dvh` follows the dynamic viewport height as browser interface elements expand or collapse.

### **7.6.4. CSS math functions**

`calc()`

```css
.sidebar {
    width: calc(100% - 250px);
}
```

`min()`

```css
.container {
    width: min(90%, 1200px);
}
```

`max()`

```css
.title {
    font-size: max(1.5rem, 2vw);
}
```

`clamp()`

```css
.title {
    font-size: clamp(1.5rem, 3vw, 3rem);
}
```

`clamp(minimum, preferred, maximum)` is particularly useful for fluid typography and responsive spacing.

### **7.6.5. Logical properties**

Traditional CSS often uses physical directions:

```css
margin-left: 1rem;
padding-right: 2rem;
```

Logical properties work according to writing direction and text flow:

```css
.card {
    margin-inline-start: 1rem;
    padding-inline-end: 2rem;
}
```

Useful logical properties:

| Logical property      | Physical concept in horizontal LTR |
| --------------------- | ---------------------------------- |
| `margin-inline-start` | Left margin                        |
| `margin-inline-end`   | Right margin                       |
| `padding-block-start` | Top padding                        |
| `padding-block-end`   | Bottom padding                     |
| `border-inline-start` | Left border                        |
| `inset-inline-start`  | Left inset                         |
| `inline-size`         | Width                              |
| `block-size`          | Height                             |

Modern layout code should generally prefer logical properties where they improve support for different writing directions.

## **7.7. Colors and color systems**

CSS supports named colors, hexadecimal, RGB, HSL, modern color functions, and system colors.

### **7.7.1. Named colors**

```css
body {
    color: navy;
    background-color: white;
}
```

### **7.7.2. Hexadecimal**

```css
.card {
    color: #172033;
    background-color: #ffffff;
}

.status {
    color: #087443;
}
```

Hex with alpha:

```css
.overlay {
    background: #00000080;
}
```

### **7.7.3. RGB and RGBA**

```css
.card {
    color: rgb(23 32 51);
}

.overlay {
    background: rgb(0 0 0 / 50%);
}
```

### **7.7.4. HSL**

HSL represents color using hue, saturation, and lightness.

```css
.button {
    background: hsl(220 85% 50%);
}
```

### **7.7.5. Color functions**

Modern CSS includes functions such as:

- `rgb()`
- `hsl()`
- `hwb()`
- `lab()`
- `lch()`
- `oklab()`
- `oklch()`
- `color()`
- `color-mix()`

Example:

```css
:root {
    --brand: oklch(55% 0.18 250);
    --brand-light: color-mix(in oklch, var(--brand), white 75%);
}
```

Relative color syntax allows one color to be derived from another by manipulating color channels. This can simplify theme and palette generation, but test colors in the actual target browsers and display environments.;


### **7.7.6. Gradients**

Linear gradient:

```css
.header {
    background: linear-gradient(
        135deg,
        #1d4ed8,
        #7c3aed
    );
}
```

Radial gradient:

```css
.hero {
    background: radial-gradient(
        circle,
        #bfdbfe,
        #1e3a8a
    );
}
```

Conic gradient:

```css
.chart {
    background: conic-gradient(
        #16a34a 0 60%,
        #f59e0b 60% 80%,
        #dc2626 80% 100%
    );
}
```

Gradients should support readability rather than compromise text contrast.

## **7.8. Typography and fonts**

Typography strongly influences readability, hierarchy, and perceived quality.

### **7.8.1. Font family**

```css
body {
    font-family: Arial, Helvetica, sans-serif;
}
```

A modern system font stack:

```css
body {
    font-family:
        system-ui,
        -apple-system,
        BlinkMacSystemFont,
        "Segoe UI",
        sans-serif;
}
```

This uses fonts available on the operating system.

### **7.8.2. Generic font families**

Common generic families:

- `serif`
- `sans-serif`
- `monospace`
- `cursive`
- `fantasy`
- `system-ui`
- `ui-serif`
- `ui-sans-serif`
- `ui-monospace`

### **7.8.3. Font size**

```css
body {
    font-size: 1rem;
}

h1 {
    font-size: 2.25rem;
}

h2 {
    font-size: 1.75rem;
}
```

Use relative units such as `rem` for scalable typography.

### **7.8.4. Font weight**

```css
.heading {
    font-weight: 700;
}

.body {
    font-weight: 400;
}
```

Common numerical weights:

| Weight | Meaning     |
| ------ | ----------- |
| 100    | Thin        |
| 200    | Extra light |
| 300    | Light       |
| 400    | Normal      |
| 500    | Medium      |
| 600    | Semi-bold   |
| 700    | Bold        |
| 800    | Extra bold  |
| 900    | Black       |

Actual supported weights depend on the selected font.

### **7.8.5. Line height**

```css
body {
    line-height: 1.6;
}
```

Unitless line-height is often preferable because it scales relative to the font size.

### **7.8.6. Text spacing**

```css
.heading {
    letter-spacing: -0.03em;
}

.paragraph {
    word-spacing: 0.05em;
}
```

Other useful properties:

```css
.text {
    text-align: left;
    text-transform: none;
    text-decoration: none;
    text-indent: 1rem;
    white-space: normal;
    overflow-wrap: anywhere;
}
```

### **7.8.7. Web fonts**

```css
@font-face {
    font-family: "Application Sans";

    src: url("/fonts/application-sans.woff2")
        format("woff2");

    font-weight: 100 900;
    font-style: normal;
    font-display: swap;
}
```

Then:

```css
body {
    font-family: "Application Sans", sans-serif;
}
```

Professional considerations:

- Prefer modern compressed formats such as WOFF2 where suitable.
- Load only needed font weights and styles.
- Avoid unnecessary font families.
- Use `font-display` deliberately.
- Ensure fallback fonts have similar metrics.
- Consider local-language glyph coverage.
- Check licensing before distributing fonts.

### **7.8.8. Variable fonts**

Variable fonts can provide a range of weights and other axes in one font file.

```css
.heading {
    font-variation-settings:
        "wght" 650,
        "wdth" 100;
}
```

For ordinary use, prefer high-level properties such as `font-weight` when they express the intended behavior.

## **7.9. Backgrounds, borders, and shadows**

### **7.9.1. Background color**

```css
.page {
    background-color: #f8fafc;
}
```

### **7.9.2. Background image**

```css
.hero {
    background-image: url("/images/banner.webp");
    background-repeat: no-repeat;
    background-position: center;
    background-size: cover;
}
```

Shorthand:

```css
.hero {
    background: #172554 url("/images/banner.webp")
        center / cover no-repeat;
}
```

### **7.9.3. Multiple backgrounds**

```css
.hero {
    background-image:
        linear-gradient(rgb(0 0 0 / 40%), rgb(0 0 0 / 40%)),
        url("/images/banner.webp");

    background-position: center;
    background-size: cover;
}
```

### **7.9.4. Box shadow**

```css
.card {
    box-shadow: 0 4px 12px rgb(15 23 42 / 8%);
}
```

Multiple shadows:

```css
.card {
    box-shadow:
        0 2px 4px rgb(15 23 42 / 5%),
        0 12px 24px rgb(15 23 42 / 8%);
}
```

### **7.9.5. Outline**

```css
button:focus-visible {
    outline: 3px solid #2563eb;
    outline-offset: 3px;
}
```

Unlike borders, outlines do not occupy layout space.

Avoid removing focus outlines without replacing them with a clearly visible alternative.

## **7.10. The CSS display model**

The `display` property determines how an element participates in layout.

### **7.10.1. Block**

```css
section {
    display: block;
}
```

A block-level box normally occupies the available inline space and begins on a new line in normal flow.

Typical elements include:

- `div`
- `section`
- `article`
- `p`
- `main`

### **7.10.2. Inline**

```css
span {
    display: inline;
}
```

Inline boxes participate in the inline formatting context and normally flow alongside text.

Typical elements include:

- `span`
- `a`
- `strong`
- `em`

### **7.10.3. Inline-block**

```css
.badge {
    display: inline-block;
    padding: 0.25rem 0.5rem;
}
```

An inline-block participates in inline flow but accepts dimensions and box-model properties in a block-like way.

### **7.10.4. None**

```css
.hidden {
    display: none;
}
```

The element is not rendered and does not occupy layout space.

This is different from `visibility: hidden`, which hides the element visually while retaining its layout space.

### **7.10.5. Flex and Grid**

```css
.container {
    display: flex;
}
```

```
.container {
    display: grid;
}
```

These create specialized layout contexts, covered in detail below.

### **7.10.6. Display contents**

```css
.wrapper {
    display: contents;
}
```

The wrapper's own principal box is removed from layout, and its children participate in the parent formatting context.

Use cautiously, especially around semantics, accessibility, and browser interoperability.

## **7.11. Positioning and stacking**

CSS supports several positioning strategies.

### **7.11.1. Static**

```css
.element {
    position: static;
}
```

This is the default. The element participates in normal flow.

### **7.11.2. Relative**

```css
.badge {
    position: relative;
    top: -2px;
}
```

Relative positioning offsets the element from its normal position without removing its original layout space.

It is frequently used to establish a containing block for absolutely positioned descendants.

### **7.11.3. Absolute**

```css
.card {
    position: relative;
}

.card-close {
    position: absolute;
    top: 0.75rem;
    right: 0.75rem;
}
```

An absolutely positioned element is removed from normal flow and positioned relative to its containing block.

### **7.11.4. Fixed**

```css
.help-button {
    position: fixed;
    right: 1.5rem;
    bottom: 1.5rem;
}
```

Fixed positioning commonly places a control relative to the viewport, although transformed or otherwise special ancestors can affect the containing block.

### **7.11.5. Sticky**

```css
.table-header {
    position: sticky;
    top: 0;
    z-index: 10;
}
```

A sticky element behaves like a relatively positioned element until it reaches a specified offset within its scrolling context.

Sticky positioning requires an inset value, such as `top: 0`, for the relevant axis.

It can behave unexpectedly if an ancestor establishes an overflow scrolling mechanism.;

### **7.11.6. Z-index**

```css
.modal {
    position: fixed;
    z-index: 1000;
}
```

The `z-index` property controls stacking within the relevant stacking context.

An element with `z-index: 999999` is not necessarily above every other page element.

### **7.11.7. Stacking contexts**

A stacking context is a self-contained layering environment.

Common ways to create one include:

- Root HTML element.
- Positioned element with non-auto `z-index`.
- Fixed or sticky positioned elements.
- Elements with certain transforms or opacity values.
- Elements with some containment or isolation properties.
- Elements with `container-type: size` or `inline-size`.

A child with a high `z-index` cannot escape the stacking order constraints of its parent stacking context.;


A good application should define a deliberate layering scale:

```css
:root {
    --z-base: 0;
    --z-dropdown: 100;
    --z-sticky: 200;
    --z-overlay: 300;
    --z-modal: 400;
    --z-toast: 500;
}
```

Use a consistent scale rather than assigning arbitrary values to individual components.

# **7.12. Flexbox**

**CSS Flexible Box Layout**, commonly called Flexbox, is a one-dimensional layout system.

It is designed to distribute space and align items along a row or column.

It is particularly useful for:

- Navigation bars.
- Toolbars.
- Button groups.
- Form controls.
- Card internals.
- Application headers.
- Sidebar layouts.
- Responsive component alignment.

## **7.12.1. Flex container**

```css
.container {
    display: flex;
}
```

The immediate children become flex items.

### **7.12.2. Main and cross axes**

Flexbox has two axes:

- Main axis: direction specified by `flex-direction`.
- Cross axis: perpendicular to the main axis.

For the default `row` direction:

- Main axis: horizontal.
- Cross axis: vertical.

For `column`:

- Main axis: vertical.
- Cross axis: horizontal.

### **7.12.3. Direction**

```css
.container {
    display: flex;
    flex-direction: row;
}
```

Possible values:

```css
.container {
    flex-direction: row;
}
```

```css
.container {
    flex-direction: row-reverse;
}
```

```css
.container {
    flex-direction: column;
}
```

```css
.container {
    flex-direction: column-reverse;
}
```

Avoid changing visual ordering in ways that conflict with the logical DOM and keyboard reading order.

### **7.12.4. Justify content**

`justify-content` controls alignment along the main axis.

```css
.container {
    display: flex;
    justify-content: center;
}
```

Possible values include:

- `flex-start`
- `flex-end`
- `center`
- `space-between`
- `space-around`
- `space-evenly`

Example:

```css
.toolbar {
    display: flex;
    justify-content: space-between;
    align-items: center;
}
```

### **7.12.5. Align items**

`align-items` aligns items along the cross axis.

```css
.container {
    display: flex;
    align-items: center;
}
```

Common values:

- `stretch`
- `flex-start`
- `flex-end`
- `center`
- `baseline`

### **7.12.6. Align content**

`align-content` controls distribution of multiple flex lines along the cross axis when wrapping creates multiple lines and there is extra space.

```css
.container {
    display: flex;
    flex-wrap: wrap;
    align-content: space-between;
}
```

It does not perform the same job as `align-items`.

### **7.12.7. Flex wrapping**

```css
.container {
    display: flex;
    flex-wrap: wrap;
}
```

Without wrapping, flex items generally try to remain on one line, subject to sizing constraints.

### **7.12.8. Gap**

```css
.container {
    display: flex;
    gap: 1rem;
}
```

Use `gap` for consistent spacing between flex items rather than adding margins to every item.

### **7.12.9. Flex grow, shrink, and basis**

These are the three central flex sizing properties.

```css
.item {
    flex-grow: 1;
    flex-shrink: 1;
    flex-basis: 200px;
}
```

Shorthand:

```css
.item {
    flex: 1 1 200px;
}
```

| Property      | Meaning                                     |
| ------------- | ------------------------------------------- |
| `flex-grow`   | How item receives positive free space       |
| `flex-shrink` | How item shrinks when space is insufficient |
| `flex-basis`  | Initial main-size basis                     |

### **7.12.10. Common Flexbox patterns**

**Centered content:**

```css
.center {
    display: flex;
    justify-content: center;
    align-items: center;
}
```

**Navigation bar:**

```css
.navbar {
    display: flex;
    align-items: center;
    justify-content: space-between;
    gap: 1rem;
}
```

**Toolbar:**

```css
.toolbar {
    display: flex;
    align-items: center;
    gap: 0.75rem;
    flex-wrap: wrap;
}
```

**Equal-width items:**

```css
.cards {
    display: flex;
    gap: 1rem;
}

.card {
    flex: 1;
    min-width: 0;
}
```

### **7.12.11. The;**`min-width: auto`**;issue**

Flex items often have an automatic minimum size based on their content.

A long string or wide table can prevent an item from shrinking as expected.

Common fix:

```css
.main-content {
    min-width: 0;
}
```

For vertical layouts where content must shrink inside a constrained container, `min-height: 0` can also be important.

### **7.12.12. Flexbox versus Grid**

| Requirement                       | Flexbox       | Grid      |
| --------------------------------- | ------------- | --------- |
| One-dimensional alignment         | Excellent     | Possible  |
| Rows and columns together         | Limited       | Excellent |
| Toolbar                           | Excellent     | Possible  |
| Card internals                    | Excellent     | Good      |
| Dashboard structure               | Possible      | Excellent |
| Complex two-dimensional placement | Less suitable | Excellent |
| Content-first layout              | Excellent     | Excellent |

Flexbox and Grid are complementary tools rather than competing technologies.

# **7.13. CSS Grid**

**CSS Grid Layout** is a two-dimensional layout system designed for coordinating rows and columns.

It is especially useful for:

- Dashboard structures.
- Analytics interfaces.
- Data-heavy screens.
- Responsive card layouts.
- Complex page templates.
- Application shell layouts.

## **7.13.1. Grid container**

```css
.dashboard {
    display: grid;
}
```

### **7.13.2. Defining columns**

```css
.dashboard {
    display: grid;
    grid-template-columns: 1fr 1fr 1fr;
    gap: 1rem;
}
```

This creates three equal fractional columns.

A more concise version:

```css
.dashboard {
    grid-template-columns: repeat(3, 1fr);
}
```

### **7.13.3. Defining rows**

```css
.dashboard {
    display: grid;
    grid-template-rows: 100px 1fr 60px;
}
```

### **7.13.4. Fractional units**

The `fr` unit distributes available space proportionally.

```css
.layout {
    display: grid;
    grid-template-columns: 1fr 2fr;
}
```

The second track receives twice the available flexible space of the first, subject to sizing constraints.

### **7.13.5. Gap**

```css
.grid {
    display: grid;
    gap: 1rem;
}
```

Separate row and column gaps:

```css
.grid {
    row-gap: 1rem;
    column-gap: 2rem;
}
```

### **7.13.6. Auto placement**

```css
.cards {
    display: grid;
    grid-template-columns: repeat(3, 1fr);
    gap: 1rem;
}
```

Grid automatically places items into the available cells unless explicit placement is specified.

### **7.13.7. Repeat, auto-fit, and minmax**

A common responsive pattern:

```css
.cards {
    display: grid;
    grid-template-columns:
        repeat(auto-fit, minmax(240px, 1fr));
    gap: 1rem;
}
```

What it means:

- `repeat()` repeats a track definition.
- `auto-fit` fits as many tracks as the available space allows and collapses unused tracks.
- `minmax(240px, 1fr)` gives each column a minimum size and allows it to grow.

For many card layouts, this avoids explicit media queries.

### **7.13.8. Named areas**

```css
.dashboard {
    display: grid;

    grid-template-columns: 260px 1fr;

    grid-template-rows: 70px 1fr 50px;

    grid-template-areas:
        "header header"
        "sidebar main"
        "footer footer";
}

.header {
    grid-area: header;
}

.sidebar {
    grid-area: sidebar;
}

.main {
    grid-area: main;
}

.footer {
    grid-area: footer;
}
```

This makes the relationship between application regions easy to understand.

### **7.13.9. Item placement**

```css
.featured-card {
    grid-column: span 2;
}
```

```css
.chart {
    grid-column: 1 / 3;
    grid-row: 2 / 4;
}
```

### **7.13.10. Implicit grid tracks**

Items may create tracks outside the explicitly declared grid.

```css
.grid {
    display: grid;
    grid-template-columns: repeat(3, 1fr);
    grid-auto-rows: minmax(100px, auto);
}
```

### **7.13.11. Alignment**

Container-level alignment:

```css
.grid {
    justify-items: stretch;
    align-items: center;
}
```

Content alignment:

```css
.grid {
    justify-content: center;
    align-content: start;
}
```

Individual item alignment:

```css
.item {
    justify-self: end;
    align-self: center;
}
```

### **7.13.12. Subgrid**

Subgrid allows a nested grid to use the parent grid's tracks.

```css
.parent {
    display: grid;
    grid-template-columns: 1fr 2fr 1fr;
}

.child {
    display: grid;
    grid-column: 1 / -1;
    grid-template-columns: subgrid;
}
```

This is especially useful for aligning nested card content across a shared layout.

Subgrid is now widely available across modern browsers, but still verify support for your precise application requirements.;

### **7.13.13. Flexbox versus Grid in a dashboard**

Use Grid for the overall layout:

```css
.app {
    display: grid;
    grid-template-columns: 250px minmax(0, 1fr);
    min-height: 100vh;
}
```

Use Flexbox for the controls inside each component:

```css
.card-header {
    display: flex;
    justify-content: space-between;
    align-items: center;
}
```

This combination is common in well-structured web applications.

# **7.14. Responsive design**

Responsive design allows a website to adapt to different viewport sizes, devices, orientations, and display environments.

It should not mean only making a desktop layout smaller.

A good responsive interface adapts its structure and priorities to the available space.

### **7.14.1. Mobile-first approach**

A mobile-first approach defines a useful small-screen layout first, then adds enhancements at wider viewports.

```css
.cards {
    display: grid;
    grid-template-columns: 1fr;
    gap: 1rem;
}

@media (min-width: 700px) {
    .cards {
        grid-template-columns: repeat(2, 1fr);
    }
}

@media (min-width: 1100px) {
    .cards {
        grid-template-columns: repeat(3, 1fr);
    }
}
```

### **7.14.2. Media queries**

General syntax:

```css
@media (condition) {
    /* CSS declarations */
}
```

Examples:

```css
@media (max-width: 600px) {
    .sidebar {
        display: none;
    }
}
```

```css
@media (orientation: landscape) {
    .toolbar {
        flex-direction: row;
    }
}
```

```css
@media (hover: hover) {
    .card:hover {
        transform: translateY(-2px);
    }
}
```

### **7.14.3. Common media features**

| Feature                  | Meaning                          |
| ------------------------ | -------------------------------- |
| `width`                  | Viewport width                   |
| `height`                 | Viewport height                  |
| `orientation`            | Portrait or landscape            |
| `hover`                  | Primary input can hover          |
| `pointer`                | Primary pointing-device accuracy |
| `prefers-color-scheme`   | User color-scheme preference     |
| `prefers-reduced-motion` | User motion preference           |
| `prefers-contrast`       | User contrast preference         |
| `forced-colors`          | Forced color mode                |

### **7.14.4. Breakpoints**

Avoid blindly selecting breakpoints based on device brands.

Choose breakpoints when the content or layout starts to become uncomfortable.

For example:

```css
@media (max-width: 720px) {
    .desktop-navigation {
        display: none;
    }
}

@media (min-width: 721px) {
    .mobile-navigation {
        display: none;
    }
}
```

Real applications often use a small, consistent breakpoint scale defined in their design system.

### **7.14.5. Responsive navigation**

A simple example:

```css
.navigation {
    display: flex;
    align-items: center;
    gap: 1rem;
}

@media (max-width: 650px) {
    .navigation {
        flex-direction: column;
        align-items: stretch;
    }
}
```

For a real mobile navigation menu, use an accessible disclosure button or a well-tested component rather than simply hiding links with CSS.

### **7.14.6. Fluid spacing and typography**

Instead of abrupt size changes:

```css
.page-title {
    font-size: clamp(1.75rem, 3vw, 3rem);
}

.page {
    padding: clamp(1rem, 3vw, 3rem);
}
```

Fluid sizing can produce smoother adaptation across intermediate screen sizes.

### **7.14.7. Responsive dashboard pattern**

```css
.app {
    display: grid;
    grid-template-columns: 250px minmax(0, 1fr);
    min-height: 100vh;
}

.main-content {
    min-width: 0;
    padding: 1.5rem;
}

.metric-grid {
    display: grid;
    grid-template-columns:
        repeat(auto-fit, minmax(min(100%, 220px), 1fr));
    gap: 1rem;
}

@media (max-width: 760px) {
    .app {
        grid-template-columns: 1fr;
    }

    .sidebar {
        display: none;
    }

    .main-content {
        padding: 1rem;
    }
}
```

The layout adapts while keeping the content area flexible.

# **7.15. Container queries**

Media queries respond to viewport conditions. Container queries allow a component to respond to the size or style of its own container.

This is extremely useful for reusable UI components.

### **7.15.1. Why container queries matter**

Consider a merchant card.

It might appear:

- In a wide dashboard.
- In a narrow sidebar.
- In a two-column report.
- In a mobile layout.

A viewport-based media query cannot always determine whether the card itself has enough space.

A container query allows the card to adapt to its own allocated region.

### **7.15.2. Basic container query**

```css
.card-container {
    container-type: inline-size;
}

.merchant-card {
    display: block;
}

@container (min-width: 500px) {
    .merchant-card {
        display: grid;
        grid-template-columns: 160px 1fr;
        align-items: center;
        gap: 1rem;
    }
}
```

The parent establishes a query container. Its descendants can then respond to its inline size.

### **7.15.3. Named containers**

```css
.dashboard-panel {
    container-type: inline-size;
    container-name: dashboard-panel;
}

@container dashboard-panel (width > 600px) {
    .panel-content {
        grid-template-columns: 1fr 1fr;
    }
}
```

### **7.15.4. Container query units**

CSS provides units such as:

- `cqw`
- `cqh`
- `cqi`
- `cqb`
- `cqmin`
- `cqmax`

Example:

```css
.card-title {
    font-size: clamp(1rem, 4cqi, 2rem);
}
```

These units derive dimensions from an eligible query container.

Container size and style queries are documented by MDN, including the distinction between a container's dimensions and custom-property values.;

### **7.15.5. When to use media versus container queries**

| Situation                                       | Recommended tool    |
| ----------------------------------------------- | ------------------- |
| Change global navigation on a narrow screen     | Media query         |
| Change card layout depending on its own width   | Container query     |
| Change overall page columns                     | Media query or Grid |
| Reusable widget inside different parent layouts | Container query     |
| Respect user motion preference                  | Media query         |

They solve different problems and work well together.

# **7.16. Pseudo-elements and generated interface decoration**

Pseudo-elements are useful for decoration without adding unnecessary HTML elements.

### **7.16.1. Before and after**

```css
.section-title::before {
    content: "";
    display: inline-block;
    width: 4px;
    height: 1.25em;
    margin-inline-end: 0.5rem;
    vertical-align: middle;
    background: #2563eb;
}
```

### **7.16.2. Tooltips**

A simple visual tooltip:

```css
.tooltip {
    position: relative;
}

.tooltip::after {
    content: attr(data-tooltip);
    position: absolute;
    inset-block-end: calc(100% + 0.5rem);
    inset-inline-start: 50%;
    transform: translateX(-50%);
    padding: 0.5rem 0.75rem;
    border-radius: 0.375rem;
    background: #172033;
    color: white;
    white-space: nowrap;
    opacity: 0;
    pointer-events: none;
}

.tooltip:hover::after,
.tooltip:focus-visible::after {
    opacity: 1;
}
```

This is a simple demonstration, not a complete accessible tooltip implementation. For interactive or essential explanatory content, use a proper interaction pattern that exposes the information to keyboard and assistive technology users.

### **7.16.3. List markers**

```css
li::marker {
    color: #2563eb;
    font-weight: bold;
}
```

### **7.16.4. Text selection**

```css
::selection {
    background: #bfdbfe;
    color: #172554;
}
```

### **7.16.5. Placeholder styling**

```css
input::placeholder {
    color: #64748b;
    opacity: 1;
}
```

Do not make placeholder text so faint that users cannot read it.

# **7.17. Transforms, transitions, and animations**

CSS supports visual movement and effects without requiring JavaScript for every interaction.

## **7.17.1. Transforms**

The `transform` property modifies an element's visual coordinate system.

**Translate:**

```css
.card {
    transform: translate(10px, 5px);
}
```

**Scale:**

```css
.card {
    transform: scale(1.05);
}
```

**Rotate:**

```css
.card {
    transform: rotate(5deg);
}
```

**Skew:**

```css
.card {
    transform: skewX(5deg);
}
```

Multiple transformations:

```css
.card {
    transform: translateY(-4px) scale(1.02);
}
```

Transforms generally change visual presentation without changing the element's normal-flow layout space.

### **7.17.2. Transform origin**

```css
.element {
    transform-origin: top left;
    transform: rotate(10deg);
}
```

The origin controls the point around which transformations occur.

### **7.17.3. Transitions**

Transitions describe how property values change over time.

```css
.button {
    background-color: #2563eb;
    transform: translateY(0);

    transition:
        background-color 180ms ease,
        transform 180ms ease;
}

.button:hover {
    background-color: #1d4ed8;
    transform: translateY(-2px);
}
```

Transition properties:

| Property                     | Purpose                       |
| ---------------------------- | ----------------------------- |
| `transition-property`        | Properties being transitioned |
| `transition-duration`        | Transition time               |
| `transition-timing-function` | Timing curve                  |
| `transition-delay`           | Delay before starting         |

### **7.17.4. Timing functions**

Common functions:

```css
transition-timing-function: linear;
```

```css
transition-timing-function: ease;
```

```css
transition-timing-function: ease-in;
```

```css
transition-timing-function: ease-out;
```

```css
transition-timing-function: ease-in-out;
```

Custom Bézier curve:

```css
transition-timing-function: cubic-bezier(
    0.2,
    0.8,
    0.2,
    1
);
```

### **7.17.5. Keyframe animations**

```css
@keyframes pulse {
    0% {
        transform: scale(1);
        opacity: 1;
    }

    50% {
        transform: scale(1.05);
        opacity: 0.7;
    }

    100% {
        transform: scale(1);
        opacity: 1;
    }
}
```

Apply the animation:

```css
.notification-indicator {
    animation: pulse 1.5s ease-in-out infinite;
}
```

### **7.17.6. Animation properties**

| Property                    | Purpose               |
| --------------------------- | --------------------- |
| `animation-name`            | Name of keyframes     |
| `animation-duration`        | Animation length      |
| `animation-delay`           | Delay                 |
| `animation-iteration-count` | Number of repetitions |
| `animation-direction`       | Direction             |
| `animation-fill-mode`       | State before/after    |
| `animation-timing-function` | Timing behavior       |
| `animation-play-state`      | Running or paused     |

### **7.17.7. Performance**

Prefer animating properties such as:

- `transform`
- `opacity`

These can often be handled efficiently by browser compositing.

Animations of layout-affecting properties such as `width`, `height`, and certain positional or spacing properties can trigger more expensive layout or paint work.

Do not add `will-change` indiscriminately. It can increase resource usage and should be reserved for measured performance problems.

### **7.17.8. Reduced motion**

Some users prefer less motion because of vestibular sensitivities or accessibility needs.

Respect their preference:

```css
@media (prefers-reduced-motion: reduce) {
    *,
    *::before,
    *::after {
        scroll-behavior: auto !important;
        animation-duration: 0.01ms !important;
        animation-iteration-count: 1 !important;
        transition-duration: 0.01ms !important;
    }
}
```

This is a broad fallback example. In mature design systems, prefer reducing or replacing non-essential motion while preserving important state information.

The `prefers-reduced-motion` media feature is widely supported and reflects a system-level user preference.;


# **7.18. Modern CSS features**

Modern CSS has evolved beyond the traditional properties commonly associated with the original CSS3 terminology.

The following are especially useful for current frontend work.

## **7.18.1. CSS custom properties**

Custom properties allow reusable values to be defined and consumed through CSS.

```css
:root {
    --color-primary: #2563eb;
    --color-success: #15803d;
    --color-danger: #dc2626;

    --space-1: 0.25rem;
    --space-2: 0.5rem;
    --space-3: 0.75rem;
    --space-4: 1rem;

    --radius-card: 0.75rem;
}
```

Use them:

```css
.button-primary {
    background: var(--color-primary);
    padding: var(--space-3) var(--space-4);
    border-radius: var(--radius-card);
}
```

Fallback:

```css
.card {
    color: var(--text-color, #172033);
}
```

Custom properties participate in inheritance and the cascade, making them useful for themes and design systems.

## **7.18.2. Dark mode**

```css
:root {
    color-scheme: light;

    --surface: #ffffff;
    --text: #172033;
    --border: #dce2ea;
}

@media (prefers-color-scheme: dark) {
    :root {
        color-scheme: dark;

        --surface: #111827;
        --text: #f8fafc;
        --border: #374151;
    }
}

body {
    background: var(--surface);
    color: var(--text);
}
```

A user-controlled theme can also be represented with an attribute:

```css
[data-theme="dark"] {
    color-scheme: dark;

    --surface: #111827;
    --text: #f8fafc;
    --border: #374151;
}
```

A production theme system should define surface, text, border, focus, status, and interaction colors consistently.

## **7.18.3. CSS nesting**

Native CSS nesting allows related selectors to be grouped.

```css
.button {
    padding: 0.75rem 1rem;
    border-radius: 0.5rem;

    &:hover {
        filter: brightness(0.95);
    }

    &:disabled {
        opacity: 0.5;
        cursor: not-allowed;
    }
}
```

It can also nest media and feature queries:

```css
.card {
    padding: 1rem;

    @media (width > 700px) {
        padding: 1.5rem;
    }
}
```

Native nesting is processed by the browser; it is not the same as Sass preprocessing. Pay attention to nesting specificity, particularly when selector lists are involved.;

## **7.18.4. Feature queries**

Use `@supports` to apply styles only when a browser supports a feature.

```css
@supports (display: grid) {
    .dashboard {
        display: grid;
    }
}
```

For a fallback:

```css
.card {
    display: block;
}

@supports (display: grid) {
    .card-grid {
        display: grid;
        grid-template-columns: repeat(2, 1fr);
    }
}
```

Feature detection is usually better than relying only on browser-name detection.

## **7.18.5. CSS scope**

The `@scope` rule can constrain the reach of selectors to a particular subtree.

Illustrative example:

```css
@scope (.merchant-panel) {
    h2 {
        color: #1d4ed8;
    }

    .button {
        border-radius: 0.5rem;
    }
}
```

This is useful for reducing global selector leakage, though project architecture and browser support should guide its adoption.

## **7.18.6. Anchor positioning**

CSS Anchor Positioning allows positioned elements to be associated with anchor elements.

Conceptually, this can simplify relationships between a control and a floating panel.

Illustrative syntax:

```css
.trigger {
    anchor-name: --menu-trigger;
}

.menu {
    position: absolute;
    position-anchor: --menu-trigger;
    position-area: block-end;
}
```

Anchor positioning is an advanced feature. Before using it as a core production dependency, verify current support and provide an appropriate fallback or alternative. The specification and browser implementation landscape continues to evolve.;

## **7.18.7. Scroll-driven animations**

Scroll-driven animations link animation progress to scrolling rather than ordinary elapsed time.

A simplified example:

```css
@keyframes reveal {
    from {
        opacity: 0;
        transform: translateY(30px);
    }

    to {
        opacity: 1;
        transform: translateY(0);
    }
}

.card {
    animation: reveal linear both;
    animation-timeline: view();
    animation-range: entry 0% entry 80%;
}
```

These features can produce scroll-linked effects without a JavaScript scroll handler.

Check current implementation support, consider reduced-motion preferences, and avoid using scroll effects that make important content difficult to access.

## **7.18.8. View Transitions**

The View Transition API enables animated transitions between visual states or document navigations in supported browsers.

A CSS example:

```css
::view-transition-old(root) {
    animation: fade-out 180ms ease;
}

::view-transition-new(root) {
    animation: fade-in 180ms ease;
}

@keyframes fade-out {
    to {
        opacity: 0;
    }
}

@keyframes fade-in {
    from {
        opacity: 0;
    }
}
```

The API also involves JavaScript when triggering transitions programmatically or managing navigation. Use it as a progressive enhancement and test the navigation and accessibility behavior without the effect.

### **7.18.9. What to adopt first**

| Feature                  | Practical priority                               |
| ------------------------ | ------------------------------------------------ |
| Custom properties        | High                                             |
| Flexbox and Grid         | High                                             |
| Media queries            | High                                             |
| Container queries        | High for reusable components                     |
| Cascade layers           | High for larger stylesheets                      |
| CSS nesting              | Useful where supported by the target environment |
| Subgrid                  | Useful for complex aligned components            |
| `:has()`                 | Useful for relational styling                    |
| Anchor positioning       | Evaluate browser support before adopting         |
| Scroll-driven animations | Optional enhancement                             |
| View Transitions         | Optional enhancement                             |

The W3C CSS Snapshot describes specification stability, while the MDN compatibility data helps determine whether a specific feature is appropriate for the browser environments in which your application runs.;

# **7.19. CSS architecture and maintainability**

A professional application needs a predictable styling architecture.

Without an explicit strategy, CSS can gradually accumulate:

- Duplicate declarations.
- Conflicting component styles.
- Excessive specificity.
- Unintended global overrides.
- Hard-to-track responsive behavior.
- Unused rules.
- Inconsistent spacing and typography.

### **7.19.1. Separation of concerns**

A simple separation:

```
HTML       → Structure and semantics
CSS        → Presentation and layout
TypeScript → Behavior and application logic
```

Avoid using CSS to simulate application logic or TypeScript to perform layout responsibilities that belong to CSS.

### **7.19.2. Suggested stylesheet structure**

```
styles/
├── main.css
│
├── reset/
│   └── reset.css
│
├── foundation/
│   ├── tokens.css
│   ├── typography.css
│   ├── colors.css
│   └── global.css
│
├── layout/
│   ├── container.css
│   ├── grid.css
│   └── navigation.css
│
├── components/
│   ├── buttons.css
│   ├── forms.css
│   ├── cards.css
│   ├── tables.css
│   └── dialogs.css
│
├── pages/
│   ├── dashboard.css
│   └── transactions.css
│
└── utilities/
    ├── spacing.css
    └── visibility.css
```

This is a conceptual organization. The actual structure depends on the framework and build tooling.

### **7.19.3. Design tokens**

Design tokens are named values representing the shared visual decisions of an application.

Example:

```css
:root {
    /* Colors */
    --color-primary: #2563eb;
    --color-secondary: #64748b;
    --color-success: #15803d;
    --color-warning: #b45309;
    --color-danger: #b91c1c;

    /* Surfaces */
    --surface-page: #f8fafc;
    --surface-card: #ffffff;
    --surface-muted: #f1f5f9;

    /* Typography */
    --font-body: system-ui, sans-serif;
    --font-code: ui-monospace, monospace;

    /* Spacing */
    --space-1: 0.25rem;
    --space-2: 0.5rem;
    --space-3: 0.75rem;
    --space-4: 1rem;
    --space-5: 1.5rem;
    --space-6: 2rem;

    /* Borders */
    --radius-sm: 0.25rem;
    --radius-md: 0.5rem;
    --radius-lg: 0.75rem;

    /* Layering */
    --z-dropdown: 100;
    --z-sticky: 200;
    --z-modal: 400;
    --z-toast: 500;
}
```

Tokens make visual consistency and theme management easier.

### **7.19.4. BEM methodology**

BEM stands for Block, Element, Modifier.

Example:

```html
<div class="merchant-card merchant-card--active">
    <h2 class="merchant-card__title">
        Merchant A
    </h2>

    <p class="merchant-card__status">
        Active
    </p>
</div>
```

CSS:

```css
.merchant-card {
    padding: 1rem;
    border: 1px solid #dce2ea;
}

.merchant-card__title {
    font-size: 1.25rem;
}

.merchant-card__status {
    color: #64748b;
}

.merchant-card--active {
    border-color: #15803d;
}
```

BEM is a naming convention, not a CSS feature. It can be useful where the application needs explicit class ownership and predictable naming.

### **7.19.5. Utility classes**

Utility classes represent small, reusable styling functions.

```css
.text-center {
    text-align: center;
}

.flex {
    display: flex;
}

.items-center {
    align-items: center;
}

.justify-between {
    justify-content: space-between;
}

.mt-4 {
    margin-top: 1rem;
}

.hidden {
    display: none;
}
```

Use them consistently. Too many unrelated one-off utility classes can become difficult to maintain.

### **7.19.6. CSS Modules**

CSS Modules scope class names to individual modules through the build system.

A component might import a stylesheet and refer to generated class names through an object:

```css
import styles from "./MerchantCard.module.css";

element.className = styles.card;
```

This reduces accidental naming conflicts between separate component stylesheets.

### **7.19.7. Sass and SCSS**

Sass is a CSS preprocessor.

It adds features such as:

- Variables.
- Mixins.
- Functions.
- Modules.
- Compile-time nesting.

Example SCSS:

```css
$primary: #2563eb;

@mixin card {
    padding: 1rem;
    border-radius: 0.75rem;
}

.merchant-card {
    @include card;
    border: 1px solid $primary;

    &:hover {
        background: lighten($primary, 40%);
    }
}
```

Note that some legacy Sass color functions are being superseded by modern module functions, and native CSS now supports several features that once required preprocessing.

Use a preprocessor where it adds value to your workflow rather than assuming all projects need one.

### **7.19.8. Tailwind CSS**

Tailwind is a utility-first CSS framework.

Example:

```html
<div class="flex items-center justify-between rounded-lg p-4 shadow">
    <h2 class="text-xl font-semibold">
        Merchant Details
    </h2>

    <button class="rounded bg-blue-600 px-4 py-2 text-white">
        View
    </button>
</div>
```

Tailwind generates CSS from the classes detected in project content.

It can speed up consistent UI development, but does not remove the need to understand CSS fundamentals such as:

- Cascade.
- Layout.
- Box model.
- Responsive behavior.
- Accessibility.
- Typography.
- Browser rendering.

### **7.19.9. Choosing an approach**

| Approach       | Strength                        |
| -------------- | ------------------------------- |
| Plain CSS      | Native, portable, no dependency |
| CSS Modules    | Local component styling         |
| BEM            | Predictable naming convention   |
| Sass           | Preprocessor features           |
| Tailwind       | Utility-first styling workflow  |
| Design tokens  | Consistency and theming         |
| Cascade layers | Explicit global precedence      |

These approaches can be combined. For example, an Angular application might use component-scoped styles, shared design tokens, native CSS Grid, and a small set of global cascade layers.

# **7.20. CSS performance optimization**

CSS performance affects rendering, responsiveness, and the user experience.

### **7.20.1. Avoid unnecessarily complex selectors**

Prefer:

```css
.merchant-card__title {
    font-weight: 700;
}
```

Rather than:

```css
body main .dashboard section div article h2 {
    font-weight: 700;
}
```

The first is easier to reason about and less coupled to the document's exact structure.

### **7.20.2. Avoid uncontrolled global rules**

A rule such as:

```css
div {
    margin: 1rem;
}
```

can create unexpected effects across unrelated parts of an application.

Prefer scoped classes:

```css
.dashboard-card {
    margin: 1rem;
}
```

### **7.20.3. Reduce layout thrashing**

Repeatedly reading layout properties and then modifying styles can force expensive layout work.

Problematic pattern:

```css
for (const item of items) {
    const width = item.offsetWidth;
    item.style.width = `${width + 10}px`;
}
```

The browser may need to repeatedly calculate layout.

A better approach is generally to batch reads and then batch writes, or use CSS classes and layout primitives instead of calculating geometry manually.

### **7.20.4. Avoid animating expensive properties**

Prefer:

```css
.card {
    transition: transform 150ms ease, opacity 150ms ease;
}

.card:hover {
    transform: translateY(-2px);
}
```

Over repeated animations that recalculate layout unnecessarily.

### **7.20.5. Font optimization**

- Load only necessary font weights.
- Use appropriate formats.
- Use sensible fallback fonts.
- Avoid loading many unrelated font families.
- Preload only resources needed early.
- Test layout shifts caused by font swapping.

### **7.20.6. CSS delivery**

A sensible production pipeline may:

1. Bundle stylesheets.
2. Remove unused CSS where safe.
3. Minify output.
4. Generate content-hashed filenames.
5. Apply compression.
6. Use sensible cache headers.
7. Deliver critical styling without delaying essential rendering unnecessarily.

Do not remove dynamically constructed or framework-generated classes without configuring the build process correctly.

### **7.20.7. Containment and content visibility**

CSS containment can limit certain layout and rendering effects to a component subtree.

```css
.widget {
    contain: layout paint;
}
```

`content-visibility` can allow the browser to skip rendering work for offscreen content in suitable cases:

```css
.report-section {
    content-visibility: auto;
    contain-intrinsic-size: auto 500px;
}
```

These are advanced optimizations. Test their effects on scrolling, sizing, focus behavior, accessibility, and layout before wide deployment.

# **7.21. Accessibility in CSS**

CSS presentation can make a semantically correct HTML document difficult to use.

Accessibility must therefore include styling decisions.

### **7.21.1. Text contrast**

Ensure that text has sufficient contrast against its background.

WCAG 2.2 defines contrast requirements for text and user-interface components. Do not depend on choosing colors that merely look different to a developer.

Use contrast-checking tools and verify the actual rendered foreground/background combinations.

### **7.21.2. Focus indicators**

Provide clear focus styling:

```css
:focus-visible {
    outline: 3px solid #2563eb;
    outline-offset: 3px;
}
```

Do not remove outlines globally.

### **7.21.3. Avoid color-only status communication**

Weak implementation:

```css
.status {
    color: green;
}
```

Better application design uses text and possibly an icon:

```html
<span class="status status--approved">
    <span aria-hidden="true">✓</span>
    Approved
</span>
```

```css
.status--approved {
    color: #166534;
}
```

The actual status text remains visible even if color distinctions cannot be perceived.

### **7.21.4. Reduced motion**

Respect the user's motion preference:

```css
@media (prefers-reduced-motion: reduce) {
    .animated-panel {
        animation: none;
        transition: none;
    }
}
```

The goal is to preserve important state information while minimizing non-essential movement.

### **7.21.5. Text resizing and zoom**

Avoid designs that fail when:

- Text size is increased.
- Viewport is zoomed.
- A screen is narrow.
- Line length changes.
- Content wraps onto several lines.

Prefer flexible heights, relative units, and content-driven layouts.

### **7.21.6. Touch targets**

Interactive controls should be large enough and sufficiently separated for practical use.

A small icon-only button with a tiny clickable region may be difficult to operate on a touchscreen.

Consider using padding and a consistent minimum interactive area rather than styling only the visible icon.

### **7.21.7. High contrast and forced colors**

Test interfaces with forced-colors settings where supported.

```css
@media (forced-colors: active) {
    .status-indicator {
        border: 1px solid currentColor;
    }
}
```

Avoid relying on box shadows and background images as the only indicators of interface state.

# **7.22. CSS for printing and documents**

HTML documents can also be rendered to paper or converted into PDFs by browsers.

Use print media queries:

```css
@media print {
    body {
        background: white;
        color: black;
    }

    nav,
    .sidebar,
    .toolbar,
    .no-print {
        display: none !important;
    }

    main {
        width: 100%;
        max-width: none;
    }

    a {
        color: black;
        text-decoration: underline;
    }
}
```

### **7.22.1. Page rules**

```css
@page {
    size: A4;
    margin: 15mm;
}
```

Landscape:

```css
@page {
    size: A4 landscape;
    margin: 12mm;
}
```

### **7.22.2. Page breaks**

```css
.report-section {
    break-inside: avoid;
}

.chapter {
    break-before: page;
}

.report-footer {
    break-after: avoid;
}
```

### **7.22.3. Print considerations**

For professional reports:

- Remove navigation and interactive controls.
- Ensure important colors remain legible in grayscale.
- Avoid splitting tables and headings awkwardly.
- Use appropriate page margins.
- Ensure links remain understandable.
- Test output in the actual target browser and print-to-PDF workflow.

# **7.23. CSS in Angular and TypeScript applications**

HTML and CSS are still the presentation foundation when using Angular or other frontend frameworks.

Frameworks primarily change how components, state, and templates are assembled.

### **7.23.1. Angular component styling**

Example component:

```js
import { Component } from "@angular/core";

@Component({
    selector: "app-merchant-card",
    templateUrl: "./merchant-card.html",
    styleUrl: "./merchant-card.css"
})
export class MerchantCardComponent {
    merchantName = "Example Store";
    status = "ACTIVE";
}
```

Template:

```html
<article class="merchant-card">
    <h2 class="merchant-card__title">
        {{ merchantName }}
    </h2>

    <span
        class="merchant-card__status"
        [class.merchant-card__status--active]="status === 'ACTIVE'"
    >
        {{ status }}
    </span>
</article>
```

Component CSS:

```css
.merchant-card {
    padding: 1.25rem;
    border: 1px solid var(--border-color);
    border-radius: var(--radius-card);
    background: var(--surface-card);
}

.merchant-card__title {
    margin-block: 0 0.5rem;
    font-size: 1.25rem;
}

.merchant-card__status--active {
    color: var(--color-success);
}
```

### **7.23.2. Angular view encapsulation**

Angular provides different component style encapsulation strategies.

The traditional default is emulated encapsulation, which scopes component styles using generated attributes.

Other modes include:

- `ViewEncapsulation.None`: Styles are not scoped by Angular.
- `ViewEncapsulation.ShadowDom`: Uses native Shadow DOM encapsulation.

Choose the mode intentionally.

Global CSS, theme tokens, resets, and component-scoped CSS should have clearly defined responsibilities.

### **7.23.3. Recommended architecture**

```
src/
├── styles/
│   ├── _tokens.css
│   ├── _reset.css
│   ├── _typography.css
│   └── styles.css
│
├── app/
│   ├── shared/
│   │   ├── button/
│   │   │   ├── button.ts
│   │   │   ├── button.html
│   │   │   └── button.css
│   │   │
│   │   └── card/
│   │
│   └── features/
│       ├── dashboard/
│       ├── merchants/
│       └── transactions/
```

This is illustrative. Follow the conventions of the Angular version and build system used by the project.

# **7.24. Complete practical example — Payment operations dashboard**

The following example brings together the major CSS concepts.

## **HTML**

```html
<div class="app-shell">
    <aside class="sidebar">
        <div class="brand">
            FEWA Operations
        </div>

        <nav aria-label="Main navigation">
            <a href="/dashboard" aria-current="page">
                Dashboard
            </a>

            <a href="/transactions">
                Transactions
            </a>

            <a href="/merchants">
                Merchants
            </a>

            <a href="/terminals">
                Terminals
            </a>

            <a href="/reports">
                Reports
            </a>
        </nav>
    </aside>

    <main class="main-content">
        <header class="page-header">
            <div>
                <h1>Dashboard</h1>
                <p>Payment operations overview</p>
            </div>

            <button class="button button--primary">
                Export Report
            </button>
        </header>

        <section class="metrics" aria-label="Key metrics">
            <article class="metric-card">
                <h2>Transactions</h2>
                <p class="metric-value">12,450</p>
                <span class="metric-note">
                    Current reporting period
                </span>
            </article>

            <article class="metric-card">
                <h2>Approved</h2>
                <p class="metric-value">12,120</p>
                <span class="status status--success">
                    Normal
                </span>
            </article>

            <article class="metric-card">
                <h2>Declined</h2>
                <p class="metric-value">330</p>
                <span class="status status--warning">
                    Monitor
                </span>
            </article>

            <article class="metric-card">
                <h2>Active Terminals</h2>
                <p class="metric-value">850</p>
                <span class="status status--success">
                    Operational
                </span>
            </article>
        </section>

        <section class="content-grid">
            <article class="panel chart-panel">
                <h2>Transaction Overview</h2>

                <div class="chart-placeholder">
                    Chart visualization
                </div>
            </article>

            <article class="panel activity-panel">
                <h2>Recent Activity</h2>

                <ul>
                    <li>Merchant registered</li>
                    <li>Terminal activated</li>
                    <li>Transaction processed</li>
                    <li>Settlement completed</li>
                </ul>
            </article>
        </section>

        <section class="panel transaction-panel">
            <h2>Recent Transactions</h2>

            <div class="table-wrapper">
                <table>
                    <caption>Recent transaction records</caption>

                    <thead>
                        <tr>
                            <th scope="col">Transaction ID</th>
                            <th scope="col">Merchant</th>
                            <th scope="col">Amount</th>
                            <th scope="col">Status</th>
                        </tr>
                    </thead>

                    <tbody>
                        <tr>
                            <td>TXN-100001</td>
                            <td>Merchant A</td>
                            <td>NPR 2,500</td>
                            <td>Approved</td>
                        </tr>

                        <tr>
                            <td>TXN-100002</td>
                            <td>Merchant B</td>
                            <td>NPR 1,200</td>
                            <td>Declined</td>
                        </tr>
                    </tbody>
                </table>
            </div>
        </section>
    </main>
</div>
```

## **CSS**

```css
/* ======================================================
   1. Design tokens
====================================================== */

:root {
    color-scheme: light;

    --color-primary: #2563eb;
    --color-success: #15803d;
    --color-warning: #b45309;
    --color-danger: #b91c1c;

    --surface-page: #f8fafc;
    --surface-card: #ffffff;
    --surface-sidebar: #172033;

    --text-primary: #172033;
    --text-secondary: #64748b;

    --border-color: #dce2ea;

    --space-1: 0.25rem;
    --space-2: 0.5rem;
    --space-3: 0.75rem;
    --space-4: 1rem;
    --space-5: 1.5rem;
    --space-6: 2rem;

    --radius-card: 0.75rem;

    --shadow-card:
        0 2px 12px rgb(15 23 42 / 5%);
}

/* ======================================================
   2. Reset and foundation
====================================================== */

*,
*::before,
*::after {
    box-sizing: border-box;
}

body {
    margin: 0;
    font-family: system-ui, sans-serif;
    color: var(--text-primary);
    background: var(--surface-page);
    line-height: 1.5;
}

button,
input,
select,
textarea {
    font: inherit;
}

button {
    cursor: pointer;
}

button:disabled {
    cursor: not-allowed;
}

/* ======================================================
   3. Application layout
====================================================== */

.app-shell {
    display: grid;
    grid-template-columns: 240px minmax(0, 1fr);
    min-height: 100vh;
}

.sidebar {
    padding: var(--space-5);
    background: var(--surface-sidebar);
    color: white;
}

.brand {
    margin-bottom: var(--space-6);
    font-size: 1.25rem;
    font-weight: 700;
}

.sidebar nav {
    display: flex;
    flex-direction: column;
    gap: var(--space-2);
}

.sidebar nav a {
    padding: var(--space-3);
    color: #cbd5e1;
    text-decoration: none;
    border-radius: 0.5rem;
}

.sidebar nav a:hover,
.sidebar nav a[aria-current="page"] {
    color: white;
    background: #334155;
}

.main-content {
    min-width: 0;
    padding: var(--space-5);
}

/* ======================================================
   4. Header and button
====================================================== */

.page-header {
    display: flex;
    justify-content: space-between;
    align-items: center;
    gap: var(--space-4);
    margin-bottom: var(--space-5);
}

.page-header h1 {
    margin: 0;
    font-size: clamp(1.5rem, 3vw, 2.25rem);
}

.page-header p {
    margin: var(--space-1) 0 0;
    color: var(--text-secondary);
}

.button {
    padding: 0.7rem 1rem;
    border: 0;
    border-radius: 0.5rem;
}

.button--primary {
    background: var(--color-primary);
    color: white;
    transition: background-color 150ms ease;
}

.button--primary:hover {
    background: #1d4ed8;
}

.button:focus-visible {
    outline: 3px solid #60a5fa;
    outline-offset: 3px;
}

/* ======================================================
   5. Metrics
====================================================== */

.metrics {
    display: grid;
    grid-template-columns:
        repeat(auto-fit, minmax(min(100%, 200px), 1fr));
    gap: var(--space-4);
    margin-bottom: var(--space-5);
}

.metric-card {
    padding: var(--space-5);
    border: 1px solid var(--border-color);
    border-radius: var(--radius-card);
    background: var(--surface-card);
    box-shadow: var(--shadow-card);
}

.metric-card h2 {
    margin: 0;
    color: var(--text-secondary);
    font-size: 0.875rem;
    font-weight: 500;
}

.metric-value {
    margin: var(--space-2) 0;
    font-size: clamp(1.75rem, 3vw, 2.25rem);
    font-weight: 700;
}

.metric-note {
    color: var(--text-secondary);
    font-size: 0.8rem;
}

/* ======================================================
   6. Status indicators
====================================================== */

.status {
    display: inline-flex;
    align-items: center;
    padding: 0.2rem 0.6rem;
    border-radius: 999px;
    font-size: 0.8rem;
    font-weight: 600;
}

.status--success {
    color: #166534;
    background: #dcfce7;
}

.status--warning {
    color: #92400e;
    background: #fef3c7;
}

/* ======================================================
   7. Content grid
====================================================== */

.content-grid {
    display: grid;
    grid-template-columns: minmax(0, 2fr) minmax(250px, 1fr);
    gap: var(--space-4);
    margin-bottom: var(--space-5);
}

.panel {
    min-width: 0;
    padding: var(--space-5);
    border: 1px solid var(--border-color);
    border-radius: var(--radius-card);
    background: var(--surface-card);
    box-shadow: var(--shadow-card);
}

.panel h2 {
    margin-top: 0;
    font-size: 1.125rem;
}

.chart-placeholder {
    display: grid;
    min-height: 250px;
    place-items: center;
    border-radius: 0.5rem;
    background: #eff6ff;
    color: #1d4ed8;
}

/* ======================================================
   8. Transactions table
====================================================== */

.table-wrapper {
    overflow-x: auto;
}

table {
    width: 100%;
    border-collapse: collapse;
    text-align: left;
}

th,
td {
    padding: 0.9rem;
    border-bottom: 1px solid var(--border-color);
    white-space: nowrap;
}

th {
    background: #f8fafc;
    color: var(--text-secondary);
    font-size: 0.8rem;
}

/* ======================================================
   9. Responsive layout
====================================================== */

@media (max-width: 950px) {
    .content-grid {
        grid-template-columns: 1fr;
    }
}

@media (max-width: 720px) {
    .app-shell {
        grid-template-columns: 1fr;
    }

    .sidebar {
        display: none;
    }

    .main-content {
        padding: var(--space-4);
    }

    .page-header {
        flex-direction: column;
        align-items: stretch;
    }
}

/* ======================================================
   10. Reduced motion
====================================================== */

@media (prefers-reduced-motion: reduce) {
    *,
    *::before,
    *::after {
        scroll-behavior: auto !important;
        animation-duration: 0.01ms !important;
        animation-iteration-count: 1 !important;
        transition-duration: 0.01ms !important;
    }
}
```

This example demonstrates a reusable design-token layer, global box sizing, Grid for the main application structure, Flexbox for individual components, fluid typography, responsive layouts, status colors, table overflow handling, and reduced-motion support.

# **7.25. Debugging and development tools**

CSS can be difficult to debug because the final rendered style is the result of many interacting rules.

Use browser developer tools systematically.

### **7.25.1. Elements panel**

Inspect:

- HTML hierarchy.
- Applied CSS.
- Computed styles.
- Box model.
- Event listeners.
- Accessibility information.

### **7.25.2. Computed styles**

The computed style view shows the final resolved value of a CSS property.

For example, if a card appears with unexpected padding, inspect:

- Which declaration set the padding.
- Which stylesheet contains it.
- Whether the declaration is crossed out.
- Whether another rule has higher cascade precedence.
- Whether a media query is active.
- Whether a custom property resolves as expected.

### **7.25.3. Layout inspection**

Modern browser developer tools can visualize:

- Flexbox containers.
- Grid tracks.
- Grid gaps.
- Box dimensions.
- Positioning.
- Scroll containers.

These overlays are extremely useful for diagnosing complex layouts.

### **7.25.4. Performance inspection**

Use browser performance tooling to investigate:

- Repeated layouts.
- Expensive paint operations.
- Layout shifts.
- Animation performance.
- Long tasks.
- Rendering delays.

### **7.25.5. CSS linting**

Stylelint can enforce stylesheet consistency.

Typical checks include:

- Invalid CSS.
- Duplicate declarations.
- Unexpected units.
- Naming conventions.
- Formatting rules.
- Potential errors.
- Design-system constraints.

Official resource: [Stylelint](https://stylelint.io/?utm_source=chatgpt.com)

### **7.25.6. Browser compatibility testing**

Useful resources:

- [MDN CSS reference](https://developer.mozilla.org/en-US/docs/Web/CSS?utm_source=chatgpt.com)
- [Can I use](https://caniuse.com/?utm_source=chatgpt.com)
- [web.dev Learn CSS](https://web.dev/learn/css/?utm_source=chatgpt.com)
- [W3C CSS Working Group](https://www.w3.org/Style/CSS/?utm_source=chatgpt.com)

Test the features your application actually depends on rather than assuming that a feature in a specification is available in every target browser.

# **7.26. CSS best-practice checklist**

## **Foundations**

- Use an intentional CSS reset.
- Apply `box-sizing: border-box`.
- Define design tokens.
- Use external stylesheets or component styles.
- Prefer classes for reusable styling.
- Keep CSS selectors relatively simple.
- Avoid unnecessary `!important`.
- Define a consistent naming convention.

## **Layout**

- Use Flexbox for one-dimensional alignment.
- Use Grid for two-dimensional layouts.
- Prefer `gap` for component spacing.
- Use responsive dimensions.
- Use `minmax()` and intrinsic sizing where appropriate.
- Avoid excessive fixed heights.
- Use logical properties where practical.
- Understand containing blocks and stacking contexts.
- Test overflow behavior.

## **Responsiveness**

- Design for narrow viewports first.
- Use content-driven breakpoints.
- Use responsive images.
- Use fluid typography where suitable.
- Test viewport resizing.
- Test zoom and text resizing.
- Use container queries for reusable components where useful.

## **Accessibility**

- Provide visible focus indicators.
- Maintain sufficient text contrast.
- Avoid communicating meaning through color alone.
- Respect reduced-motion preferences.
- Ensure content remains usable at higher zoom levels.
- Preserve keyboard and reading order.
- Test forced-colors behavior where relevant.

## **Performance**

- Avoid unnecessarily complex selectors.
- Avoid excessive font downloads.
- Minify production CSS.
- Remove unused styles carefully.
- Avoid unneeded layout-affecting animations.
- Use `content-visibility` only where suitable.
- Measure performance rather than guessing.

## **Security and maintainability**

- Keep style and application logic separated.
- Avoid dynamic injection of untrusted HTML.
- Use framework-safe styling and rendering mechanisms.
- Review third-party CSS and components.
- Establish clear ownership of global and component styles.
- Test component isolation and theme behavior.

# **7.27. Practical exercises**

### **Exercise 1 — CSS fundamentals**

Create a simple web page and implement:

- External stylesheet.
- Typography.
- Colors.
- Box model.
- Borders.
- Margins and padding.
- Hover and focus states.

### **Exercise 2 — Navigation bar**

Build a responsive navigation bar with:

- Logo.
- Navigation links.
- Active-page indicator.
- User profile section.
- Mobile layout.

### **Exercise 3 — Merchant cards**

Create a card system for merchants.

Each card should display:

- Merchant name.
- Merchant ID.
- Status.
- Currency.
- Last activity.

Use Grid and Flexbox.

### **Exercise 4 — Dashboard layout**

Create a complete dashboard with:

- Sidebar.
- Top navigation.
- Main content.
- Metric cards.
- Chart container.
- Transaction table.

It should work on desktop, tablet, and mobile.

### **Exercise 5 — Design system**

Build a reusable token system containing:

- Colors.
- Typography.
- Spacing.
- Border radius.
- Shadows.
- Z-index levels.
- Light and dark themes.

### **Exercise 6 — Container queries**

Create a merchant card that changes its layout based on the width of its own container rather than the viewport.

### **Exercise 7 — Form styling**

Build an accessible form system with:

- Text fields.
- Selects.
- Checkboxes.
- Radio buttons.
- Errors.
- Disabled controls.
- Focus indicators.
- Success and error states.

### **Exercise 8 — Animations**

Create:

- Button hover transitions.
- Modal entrance and exit.
- Notification animation.
- Loading indicator.

Ensure reduced-motion preferences are respected.

### **Exercise 9 — Print stylesheet**

Build a transaction report that:

- Uses a suitable A4 print layout.
- Hides navigation and action controls.
- Avoids splitting important sections.
- Uses readable typography.
- Includes all relevant table information.

### **Exercise 10 — CSS architecture**

Take a small application stylesheet and refactor it to use:

- Cascade layers.
- Design tokens.
- A consistent class naming scheme.
- Component-level organization.
- Shared responsive rules.
- Linting.

# **7.28. Knowledge assessment**

**Foundations**

1. What is CSS, and how does it participate in rendering?
2. What is the difference between a CSS rule and a declaration?
3. What are selectors and combinators?
4. What is the difference between a pseudo-class and pseudo-element?
5. What is the cascade?
6. How is specificity calculated?
7. What is inheritance?
8. What are cascade layers?
9. Why is extensive use of `!important` problematic?

**Box model and sizing**

10. Explain content-box and border-box.
11. What is margin collapsing?
12. What is the difference between margin and padding?
13. Explain `overflow: auto` and `overflow: hidden`.
14. What is the difference between `em` and `rem`?
15. What are dynamic viewport units?
16. Why are logical properties useful?
17. How do `min()`, `max()`, and `clamp()` work?

**Layout**

18. What is the difference between block, inline, and inline-block?
19. Explain normal flow.
20. What is the difference between relative, absolute, fixed, and sticky positioning?
21. What is a stacking context?
22. How does Flexbox distribute space?
23. Explain flex-grow, flex-shrink, and flex-basis.
24. What is the difference between `justify-content` and `align-items`?
25. What is CSS Grid?
26. Explain `1fr`, `minmax()`, and `repeat()`.
27. What does `subgrid` do?
28. When should you use Flexbox versus Grid?

**Responsive design**

29. What is mobile-first design?
30. What is a media query?
31. What is a container query?
32. What is the difference between viewport and container-relative styling?
33. What is the purpose of `srcset` in an HTML image?
34. How should breakpoints be selected?

**Visual styling**

35. What are CSS custom properties?
36. How can CSS support dark mode?
37. What is a variable font?
38. What is the difference between a transition and an animation?
39. Why is transform often preferable to animating width or height?
40. What does `prefers-reduced-motion` do?

**Professional practice**

41. What are design tokens?
42. Explain BEM.
43. What are CSS Modules?
44. What problem does Sass solve?
45. What is Tailwind CSS?
46. How can CSS containment help performance?
47. How do you debug specificity conflicts?
48. How would you design a reusable and accessible payment dashboard?
49. How would you organize CSS across a large Angular application?
50. How would you ensure compatibility with the browsers supported by your product?

# **7.29. Further reading and official references**

| Resource                                                                                                                                           | Focus                                  |
| -------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------- |
| [W3C CSS Snapshot 2026](https://www.w3.org/TR/css/?utm_source=chatgpt.com)                                                                         | Current CSS specification profile      |
| [W3C CSS Working Group — Current Work](https://www.w3.org/Style/CSS/current-work.en?utm_source=chatgpt.com)                                        | Specification status and upcoming work |
| [MDN — Specificity](https://developer.mozilla.org/en-US/docs/Web/CSS/Guides/Cascade/Specificity?utm_source=chatgpt.com)                            | Selector specificity                   |
| [MDN — CSS Cascade](https://developer.mozilla.org/en-US/docs/Web/CSS/Guides/Cascade/Introduction?utm_source=chatgpt.com)                           | Cascade and declaration precedence     |
| [MDN — Position](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Properties/position?utm_source=chatgpt.com)                            | Positioning                            |
| [MDN — Stacking Context](https://developer.mozilla.org/en-US/docs/Web/CSS/Guides/Positioned_layout/Stacking_context?utm_source=chatgpt.com)        | Layering and stacking contexts         |
| [MDN — Subgrid](https://developer.mozilla.org/en-US/docs/Web/CSS/Guides/Grid_layout/Subgrid?utm_source=chatgpt.com)                                | Advanced Grid layout                   |
| [MDN — CSS Nesting](https://developer.mozilla.org/en-US/docs/Web/CSS/Guides/Nesting?utm_source=chatgpt.com)                                        | Native CSS nesting                     |
| [MDN — Container Queries](https://developer.mozilla.org/en-US/docs/Web/CSS/Guides/Containment/Container_queries?utm_source=chatgpt.com)            | Component-responsive styling           |
| [MDN — Reduced Motion](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/At-rules/%40media/prefers-reduced-motion?utm_source=chatgpt.com) | Motion preferences                     |
| [MDN — Relative Colors](https://developer.mozilla.org/en-US/docs/Web/CSS/Guides/Colors/Using_relative_colors?utm_source=chatgpt.com)               | Modern color features                  |
| [web.dev — Learn CSS](https://web.dev/learn/css/?utm_source=chatgpt.com)                                                                           | Guided CSS learning                    |
| [CSS-Tricks](https://css-tricks.com/?utm_source=chatgpt.com)                                                                                       | Practical CSS techniques               |
| [Stylelint](https://stylelint.io/?utm_source=chatgpt.com)                                                                                          | CSS linting                            |
| [Can I use](https://caniuse.com/?utm_source=chatgpt.com)                                                                                           | Browser support lookup                 |