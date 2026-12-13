# **HTML5: HyperText Markup Language**

## **1. Introduction to HTML**

**HTML (HyperText Markup Language)** is the standard markup language used to describe the structure and meaning of web documents.

It defines the elements that browsers interpret to construct a document, including:

- Headings and paragraphs.
- Navigation and hyperlinks.
- Images, audio, and video.
- Forms and interactive controls.
- Tables and structured information.
- Document metadata.
- Embedded content.
- Semantic regions and application interfaces.

HTML is not a general-purpose programming language. It describes document structure and semantics. CSS controls presentation, while JavaScript and TypeScript provide application behavior.

### **1.1. The web technology stack**

**HTML — Structure and meaning**

Elements, content, forms, links, semantic structure

**CSS — Presentation and layout**

Typography, colors, spacing, responsive design, animation

**JavaScript / TypeScript — Behavior and application logic**

Events, validation, state, API calls, dynamic interfaces

**Web Browser**

HTML parser · DOM · CSS engine · JavaScript engine · Rendering engine

Example:

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Merchant Dashboard</title>
</head>
<body>
    <header>
        <h1>Merchant Dashboard</h1>
    </header>

    <main>
        <section aria-labelledby="merchant-heading">
            <h2 id="merchant-heading">Merchant Information</h2>
            <p>Welcome to the merchant management system.</p>
        </section>
    </main>

    <footer>
        <p>&copy; 2026 Example Fintech</p>
    </footer>
</body>
</html>
```

### **1.2. HTML5 and the living standard**

The term *HTML5* is still widely used to describe modern HTML development. Historically, HTML5 introduced major improvements in document semantics, multimedia, form controls, and browser APIs.

However, modern HTML is not frozen at a version called HTML5. The WHATWG maintains the HTML Living Standard, which is continuously updated. The current standard was updated on November 26, 2026.


For modern development, understand:

- HTML5-era features.
- The WHATWG HTML Living Standard.
- Browser interoperability.
- Accessibility standards.
- Related Web APIs.
- Compatibility with the browsers supported by your application.

Useful references:

- [WHATWG HTML Living Standard](https://html.spec.whatwg.org/multipage/index.html?utm_source=chatgpt.com)
- [MDN HTML elements reference](https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Elements?utm_source=chatgpt.com)

## **2. Document structure**

A valid HTML document typically has four foundational components:

1. Doctype declaration.
2. Root `<html>` element.
3. Document metadata inside `<head>`.
4. Visible document content inside `<body>`.

### **2.1. Doctype**

```html
<!DOCTYPE html>
```

The HTML5-compatible doctype instructs browsers to render the document in standards mode rather than legacy quirks mode.

It is not an HTML element. It is a document declaration.

Always include it.

### **2.2. Root element**

```html
<html lang="en">
    ...
</html>
```

The `<html>` element represents the root of the document.

The `lang` attribute identifies the document's primary language.

Examples:

```html
<html lang="en">
<html lang="ne">
<html lang="ru">
```

For multilingual content, individual elements can override the document language:

```html
<p>
    Welcome to our application.
    <span lang="ne">नमस्ते</span>
</p>
```

Language information is important for screen-reader pronunciation, language-aware processing, and other browser and assistive-technology behavior.

[image](https://www.google.com/s2/favicons?domain=https://html.spec.whatwg.org\&sz=32)

html.spec.whatwg.org+1



### **2.3. Head**

The `<head>` element contains document metadata and references to resources.

Common elements:

| Element    | Purpose                              |
| ---------- | ------------------------------------ |
| `<title>`  | Browser tab and document title       |
| `<meta>`   | Metadata and configuration           |
| `<link>`   | External resources and relationships |
| `<style>`  | Embedded CSS                         |
| `<script>` | JavaScript                           |
| `<base>`   | Base URL for relative URLs           |

Example:

```html
<head>
    <meta charset="UTF-8">

    <meta
        name="viewport"
        content="width=device-width, initial-scale=1.0"
    >

    <meta
        name="description"
        content="Merchant management and payment analytics."
    >

    <title>Merchant Management | FEWA</title>

    <link rel="stylesheet" href="/assets/app.css">
    <link rel="icon" href="/favicon.ico">
</head>
```

### **2.4. Character encoding**

```
<meta charset="UTF-8">
```

UTF-8 supports a broad range of writing systems and is the standard practical choice for modern HTML documents.

It supports:

- English.
- Nepali.
- Russian.
- Sanskrit.
- Chinese.
- Japanese.
- Mathematical symbols.
- Emoji.
- Other Unicode characters.

Place the character encoding declaration near the beginning of the document's `<head>`.

### **2.5. Viewport metadata**

```html
<meta
    name="viewport"
    content="width=device-width, initial-scale=1.0"
>
```

This tells mobile browsers to use the device's layout viewport and an initial scale of 1.

Without suitable viewport metadata, a mobile browser may use a wider virtual layout viewport and scale the rendered page down.

Avoid setting `user-scalable=no` or restrictive maximum-scale values because they can prevent users from zooming.

### **2.6. Body**

The `<body>` element contains the document's visible content.

```html
<body>
    <header>
        <h1>Payment Operations Portal</h1>
    </header>

    <main>
        <p>Manage payment operations.</p>
    </main>

    <footer>
        <small>Version 1.0</small>
    </footer>
</body>
```

The body should contain content organized according to meaning and function rather than merely visual appearance.

## **3. HTML syntax and fundamental concepts**

### **3.1. Elements**

An HTML element generally consists of:

- Opening tag.
- Content.
- Closing tag.

```html
<p>This is a paragraph.</p>
```

Here:

- `<p>` is the opening tag.
- `This is a paragraph.` is the content.
- `</p>` is the closing tag.

Some elements are void elements and do not have closing tags.

Examples:

```html
<img src="logo.png" alt="Company logo">
<br>
<hr>
<input type="text">
<meta charset="UTF-8">
<link rel="stylesheet" href="app.css">
```

Common void elements include:

`area`, `base`, `br`, `col`, `embed`, `hr`, `img`, `input`, `link`, `meta`, `source`, `track`, and `wbr`.

Do not add arbitrary closing tags to void elements.

### **3.2. Attributes**

Attributes provide additional information or configuration for elements.

```html
<a href="/dashboard" target="_self">
    Dashboard
</a>
```

Here:

- `href` specifies the destination.
- `target` specifies the browsing context.

Another example:

```html
<input
    type="email"
    id="email"
    name="email"
    required
>
```

Common attributes include:

| Attribute | Purpose                             |
| --------- | ----------------------------------- |
| `id`      | Unique document identifier          |
| `class`   | CSS and scripting classification    |
| `name`    | Form submission field name          |
| `href`    | Link destination                    |
| `src`     | Resource URL                        |
| `alt`     | Alternative text                    |
| `title`   | Advisory information                |
| `value`   | Control value                       |
| `type`    | Element or input type               |
| `role`    | Accessibility semantics             |
| `aria-*`  | Accessibility states and properties |
| `data-*`  | Custom application data             |

### **3.3. Boolean attributes**

Boolean attributes are enabled by their presence.

For example:

```html
<input type="text" required>
<input type="text" disabled>
<input type="checkbox" checked>
```

The following is a common mistake:

```html
<input required="false">
```

This does not mean that `required` is disabled. The attribute is present, so the input remains required.

Correct:

```html
<input>
```

Or:

```html
<input required>
```

This matters particularly when rendering HTML from JavaScript frameworks.

### **3.4. Nesting**

HTML elements can contain other elements according to their permitted content models.

Correct:

```html
<article>
    <h2>Transaction Summary</h2>
    <p>Transaction processed successfully.</p>
</article>
```

Incorrect nesting:

```html
<p>
    Paragraph starts
    <div>Block content</div>
</p>
```

A paragraph cannot contain arbitrary flow content such as a `<div>`.

Browsers attempt to recover from malformed HTML, but relying on error recovery makes the DOM harder to predict.

### **3.5. Text escaping and entities**

Certain characters have special meaning in HTML syntax.

Examples:

| Character          | Entity   |
| ------------------ | -------- |
| `&`                | `&amp;`  |
| `<`                | `&lt;`   |
| `>`                | `&gt;`   |
| `"`                | `&quot;` |
| `'`                | `&apos;` |
| Copyright          | `&copy;` |
| Non-breaking space | `&nbsp;` |

Example:

```html
<p>
    Use &lt;script&gt; carefully.
</p>
```

Output:

```html
Use <script> carefully.
```

When inserting user-controlled content, use safe text APIs or context-aware output encoding rather than concatenating strings into HTML markup.

### **3.6. Comments**

```html
<!-- Navigation section -->

<nav>
    <a href="/">Home</a>
</nav>
```

HTML comments are useful for source organization, but they are delivered to the browser and should not contain secrets or credentials.

## **4. Content categories and semantic elements**

HTML elements are classified into categories such as:

- Metadata content.
- Flow content.
- Sectioning content.
- Heading content.
- Phrasing content.
- Embedded content.
- Interactive content.
- Palpable content.

These categories describe how elements can be combined and what kinds of content they can contain.

[image](https://www.google.com/s2/favicons?domain=https://html.spec.whatwg.org\&sz=32)

html.spec.whatwg.org+1



Understanding these classifications helps prevent invalid nesting and improves document semantics.

### **4.1. Generic containers**

Two common generic containers are:

`<div>`

A generic block-level container.

```html
<div class="merchant-card">
    <h2>Merchant A</h2>
    <p>Status: Active</p>
</div>
```

`<span>`

A generic inline container.

```html
<p>
    Payment status:
    <span class="status-success">Approved</span>
</p>
```

Use them when no more meaningful semantic element applies.

### **4.2. Semantic versus non-semantic markup**

Consider:

```html
<div class="navigation">
    <div class="link">Dashboard</div>
</div>
```

This visually might resemble navigation, but the elements do not communicate navigation semantics.

A better version:

```html
<nav aria-label="Main navigation">
    <a href="/dashboard">Dashboard</a>
</nav>
```

Semantic elements communicate purpose to browsers, assistive technologies, developers, and other software.


## **5. Semantic HTML**

Semantic HTML means choosing elements according to their meaning rather than using tags purely for visual styling.

This is one of the most important principles of professional HTML development.

### **5.1. Structural semantic elements**

| Element     | Meaning                    | Typical use                       |
| ----------- | -------------------------- | --------------------------------- |
| `<header>`  | Introductory content       | Page or section header            |
| `<nav>`     | Navigation region          | Main or secondary navigation      |
| `<main>`    | Dominant page content      | Primary page content              |
| `<section>` | Thematic section           | Group of related content          |
| `<article>` | Self-contained composition | Article, independent post, widget |
| `<aside>`   | Indirectly related content | Sidebar or related information    |
| `<footer>`  | Footer for an area         | Copyright, related links          |
| `<search>`  | Search-related region      | Search and filtering interface    |
| `<address>` | Contact information        | Author or organization contact    |

These elements have distinct semantic responsibilities.


### **5.2. Header**

```html
<header>
    <img src="/assets/logo.svg" alt="FEWA">

    <h1>Merchant Management Portal</h1>

    <nav aria-label="Primary navigation">
        <a href="/dashboard">Dashboard</a>
        <a href="/merchants">Merchants</a>
        <a href="/terminals">Terminals</a>
    </nav>
</header>
```

A document may have multiple `<header>` elements: a global page header and introductory headers inside articles or sections.

### **5.3. Navigation**

```html
<nav aria-label="Primary">
    <ul>
        <li><a href="/dashboard">Dashboard</a></li>
        <li><a href="/transactions">Transactions</a></li>
        <li><a href="/reports">Reports</a></li>
    </ul>
</nav>
```

Use `<nav>` for a significant group of navigation links, not every collection of links.

### **5.4. Main**

```html
<main id="main-content">
    <h1>Transaction Management</h1>

    <section aria-labelledby="recent-heading">
        <h2 id="recent-heading">Recent Transactions</h2>
        <!-- Transaction list -->
    </section>
</main>
```

The main region should represent the document's primary content. A page should normally have one visible main content region.

### **5.5. Section**

A section represents a thematic grouping of content.

```html
<section aria-labelledby="merchant-section-heading">
    <h2 id="merchant-section-heading">Merchant Information</h2>
    <p>Manage registered merchant information.</p>
</section>
```

A good section normally has a heading.

Do not use `<section>` merely because you want a block-level CSS container.

### **5.6. Article**

Use `<article>` for self-contained content that could reasonably be distributed or reused independently.

```html
<article>
    <header>
        <h2>Transaction #TXN-100001</h2>
        <p>Payment authorization result</p>
    </header>

    <p>Transaction approved.</p>

    <footer>
        <time datetime="2026-11-26T10:30:00+05:45">
            November 26, 2026, 10:30 AM
        </time>
    </footer>
</article>
```

### **5.7. Aside**

```html
<aside aria-label="Additional information">
    <h2>Related Reports</h2>

    <ul>
        <li><a href="/reports/daily">Daily Report</a></li>
        <li><a href="/reports/monthly">Monthly Report</a></li>
    </ul>
</aside>
```

### **5.8. Footer**

```html
<footer>
    <p>&copy; 2026 FEWA</p>
    <a href="/privacy">Privacy Policy</a>
    <a href="/terms">Terms of Service</a>
</footer>
```

A footer may belong to the whole page or to an individual article or section.

### **5.9. Search**

The `<search>` element represents a region containing search or filtering functionality.

```html
<search>
    <form action="/transactions" method="get">
        <label for="transaction-search">
            Search transactions
        </label>

        <input
            id="transaction-search"
            name="q"
            type="search"
        >

        <button type="submit">Search</button>
    </form>
</search>
```

This communicates the purpose of the region more clearly than an arbitrary generic container.

## **6. Headings, paragraphs, lists, and text semantics**

### **6.1. Headings**

HTML provides six heading levels:

```html
<h1>Payment Management</h1>

<h2>Transaction Processing</h2>

<h3>Authorization</h3>

<h4>Issuer Response</h4>

<h5>Response Code</h5>

<h6>Additional Details</h6>
```

Headings create the document's navigational hierarchy.

Professional practices:

- Use headings to represent structure.
- Maintain meaningful heading relationships.
- Do not choose heading levels based only on font size.
- Do not use headings as generic containers.
- Avoid arbitrary jumps in the hierarchy.
- Style headings using CSS.

Example:

```html
<main>
    <h1>Merchant Management</h1>

    <section>
        <h2>Merchant Profile</h2>

        <section>
            <h3>Business Information</h3>
        </section>

        <section>
            <h3>Settlement Information</h3>
        </section>
    </section>
</main>
```

### **6.2. Paragraphs**

```html
<p>
    The payment transaction has been processed.
</p>
```

Use `<p>` for paragraphs of text, not arbitrary layout spacing.

### **6.6.3. Line breaks**

```html
<p>
    Kathmandu, Nepal<br>
    Bagmati Province<br>
    Nepal
</p>
```

`<br>` should represent a meaningful line break, such as in an address or poem.

Do not use repeated `<br>` elements to create page spacing. Use CSS.

### **6.6.4. Horizontal rule**

```html
<h2>Transaction Details</h2>
<hr>
<h2>Settlement Details</h2>
```

`<hr>` represents a thematic break between paragraphs or sections of content.

### **6.6.5. Lists**

**Unordered list**

```html
<ul>
    <li>Payment processing</li>
    <li>Merchant management</li>
    <li>Terminal management</li>
</ul>
```

**Ordered list**

```html
<ol>
    <li>Validate request</li>
    <li>Authorize transaction</li>
    <li>Record transaction result</li>
    <li>Publish notification</li>
</ol>
```

**Description list**

```html
<dl>
    <dt>Terminal ID</dt>
    <dd>VB90-001</dd>

    <dt>Merchant ID</dt>
    <dd>1001</dd>

    <dt>Status</dt>
    <dd>ACTIVE</dd>
</dl>
```

Description lists are useful for term-definition pairs and other name-value groupings.

### **6.6.6. Inline text semantics**

| Element        | Meaning                            |
| -------------- | ---------------------------------- |
| `<strong>`     | Strong importance                  |
| `<em>`         | Stress emphasis                    |
| `<b>`          | Attention without added importance |
| `<i>`          | Alternate voice or idiomatic text  |
| `<mark>`       | Highlighted or relevant text       |
| `<small>`      | Side comments or fine print        |
| `<del>`        | Deleted content                    |
| `<ins>`        | Inserted content                   |
| `<sub>`        | Subscript                          |
| `<sup>`        | Superscript                        |
| `<code>`       | Computer code                      |
| `<kbd>`        | User keyboard input                |
| `<samp>`       | Program output                     |
| `<var>`        | Variable                           |
| `<abbr>`       | Abbreviation                       |
| `<cite>`       | Title of a work                    |
| `<q>`          | Short quotation                    |
| `<blockquote>` | Extended quotation                 |
| `<time>`       | Machine-readable date/time         |

Example:

```html
<p>
    <strong>Important:</strong>
    Do not share authentication credentials.
</p>

<p>
    Press <kbd>Ctrl</kbd> + <kbd>S</kbd> to save.
</p>

<p>
    The transaction result is:
    <samp>APPROVED</samp>
</p>

<p>
    The value of <var>amount</var> must be positive.
</p>

<p>
    The service uses <abbr title="Application Programming Interface">
        API
    </abbr> communication.
</p>
```

### **6.6.7. Date and time**

```html
<time datetime="2026-11-26">
    November 26, 2026
</time>
```

For a timestamp:

```html
<time datetime="2026-11-26T09:30:00+05:45">
    9:30 AM, November 26
</time>
```

The `datetime` attribute provides a machine-readable representation.

This is useful for:

- Search engines.
- Browser processing.
- Structured document data.
- Applications extracting dates.
- Localization and display.

## **6.7. Links and navigation**

Hyperlinks connect documents and resources.

The `<a>` element is used for navigation, while `<button>` should be used for actions.

### **6.7.1. Basic hyperlinks**

```html
<a href="https://example.com">
    Visit Example
</a>
```

Internal navigation:

```html
<a href="/dashboard">Dashboard</a>
<a href="/merchants/1001">Merchant Details</a>
```

Fragment navigation:

```html
<a href="#transaction-history">Transaction History</a>

<section id="transaction-history">
    <h2>Transaction History</h2>
</section>
```

### **6.7.2. URL forms**

| Form          | Example                 | Meaning                     |
| ------------- | ----------------------- | --------------------------- |
| Absolute URL  | `https://example.com/a` | Full destination            |
| Root-relative | `/dashboard`            | Relative to origin root     |
| Relative      | `reports/monthly`       | Relative to current URL     |
| Fragment      | `#details`              | Element in current document |
| Query         | `?status=approved`      | Query parameters            |

### **6.7.3. Opening a new tab**

```html
<a
    href="https://example.com"
    target="_blank"
    rel="noopener noreferrer"
>
    Open Example
</a>
```

`noopener` prevents the opened browsing context from gaining access to the opener through `window.opener`.

Modern browsers implicitly apply `noopener` behavior for `target="_blank"`, but making the security intention explicit is still useful. `noreferrer` additionally suppresses the referrer header.


### **6.7.4. Links versus buttons**

Use a link when the user is navigating:

```html
<a href="/transactions">
    View Transactions
</a>
```

Use a button when the user is triggering an action:

```html
<button type="button">
    Refresh Data
</button>
```

Do not use:

```html
<div onclick="deleteTransaction()">
    Delete
</div>
```

A native button already provides expected keyboard and accessibility behavior.

### **6.7.5. Downloads**

```html
<a href="/documents/statement.pdf" download>
    Download Statement
</a>
```

The browser's actual behavior depends on the resource, origin, headers, and download policy.

### **6.7.6. Email and telephone links**

```html
<a href="mailto:support@example.com">
    Contact Support
</a>
```

```html
<a href="tel:+977123456789">
    Call Support
</a>
```

## **6.8. Tables and structured data**

HTML tables represent tabular data—not page layout.

Use CSS Grid, Flexbox, or other CSS layout techniques for page structure.

### **6.8.1. Basic table**

```html
<table>
    <thead>
        <tr>
            <th>Transaction ID</th>
            <th>Amount</th>
            <th>Status</th>
        </tr>
    </thead>

    <tbody>
        <tr>
            <td>TXN-100001</td>
            <td>NPR 2,500</td>
            <td>APPROVED</td>
        </tr>

        <tr>
            <td>TXN-100002</td>
            <td>NPR 1,200</td>
            <td>DECLINED</td>
        </tr>
    </tbody>
</table>
```

### **6.8.2. Table structure**

| Element      | Role                       |
| ------------ | -------------------------- |
| `<table>`    | Table container            |
| `<caption>`  | Table title or description |
| `<thead>`    | Header rows                |
| `<tbody>`    | Main data rows             |
| `<tfoot>`    | Footer or summary rows     |
| `<tr>`       | Table row                  |
| `<th>`       | Header cell                |
| `<td>`       | Data cell                  |
| `<colgroup>` | Column grouping            |
| `<col>`      | Column configuration       |

### **6.8.3. Accessible table headers**

```html
<table>
    <caption>Merchant Transaction Summary</caption>

    <thead>
        <tr>
            <th scope="col">Merchant ID</th>
            <th scope="col">Transaction Count</th>
            <th scope="col">Total Amount</th>
        </tr>
    </thead>

    <tbody>
        <tr>
            <th scope="row">1001</th>
            <td>250</td>
            <td>NPR 500,000</td>
        </tr>
    </tbody>
</table>
```

The caption identifies the table, and `scope` helps communicate the relationship between header cells and data cells.


### **6.8.4. Merged cells**

```html
<table>
    <tr>
        <th rowspan="2">Merchant</th>
        <th colspan="2">Transactions</th>
    </tr>

    <tr>
        <th>Approved</th>
        <th>Declined</th>
    </tr>

    <tr>
        <td>Merchant A</td>
        <td>100</td>
        <td>5</td>
    </tr>
</table>
```

Use `rowspan` and `colspan` when the actual table structure requires them.

Avoid excessively complex table layouts because they make navigation and comprehension harder.

### **6.8.5. When not to use tables**

Do not use tables merely to:

- Arrange page columns.
- Center a login form.
- Create general card layouts.
- Control spacing.
- Position dashboard widgets.

Those tasks belong to CSS layout systems.

# **6.9. Forms and form controls**

Forms are one of HTML's most important features.

They allow users to submit information to a server or interact with a client-side application.

Common use cases:

- Login and authentication.
- Merchant onboarding.
- Customer information.
- Payment request entry.
- Transaction filtering.
- Search.
- Configuration management.
- File uploads.

## **6.9.1. Basic form**

```html
<form action="/api/merchants" method="post">
    <label for="merchant-name">
        Merchant Name
    </label>

    <input
        id="merchant-name"
        name="merchant_name"
        type="text"
        required
    >

    <button type="submit">
        Create Merchant
    </button>
</form>
```

Important attributes:

| Attribute      | Meaning                              |
| -------------- | ------------------------------------ |
| `action`       | Submission destination               |
| `method`       | HTTP method                          |
| `enctype`      | Form encoding                        |
| `target`       | Browsing context for response        |
| `autocomplete` | Autocomplete behavior                |
| `novalidate`   | Disable native constraint validation |
| `name`         | Submitted field name                 |
| `required`     | Field is required                    |
| `disabled`     | Control is disabled                  |
| `readonly`     | Value cannot be edited normally      |

### **6.9.2. GET versus POST**

**GET**

```html
<form action="/transactions" method="get">
    <input
        type="search"
        name="q"
        placeholder="Search transactions"
    >

    <button type="submit">Search</button>
</form>
```

GET is suitable for read-oriented requests and query-based navigation. Parameters typically appear in the URL.

**POST**

```html
<form action="/api/merchants" method="post">
    <input name="merchant_name" required>
    <button type="submit">Submit</button>
</form>
```

POST is normally used when submitting data that causes server-side processing or changes state.

HTTPS is necessary for protecting data in transit. POST does not itself provide encryption, confidentiality, or CSRF protection.

### **6.9.3. Label**

Always associate form controls with labels.

Explicit association:

```html
<label for="email">Email Address</label>

<input
    id="email"
    name="email"
    type="email"
>
```

Implicit association:

```html
<label>
    Email Address

    <input
        name="email"
        type="email"
    >
</label>
```

Explicit association using `for` and `id` is often clearer in more complex forms.

Do not rely on placeholder text as the only label.

### **6.9.4. Input types**

HTML provides many specialized input types.

| Input type       | Purpose                  |
| ---------------- | ------------------------ |
| `text`           | General text             |
| `password`       | Password entry           |
| `email`          | Email address            |
| `url`            | URL                      |
| `tel`            | Telephone number         |
| `number`         | Numeric value            |
| `search`         | Search query             |
| `date`           | Calendar date            |
| `time`           | Time                     |
| `datetime-local` | Local date and time      |
| `month`          | Month                    |
| `week`           | Week                     |
| `range`          | Numeric range            |
| `color`          | Color selection          |
| `checkbox`       | Boolean/multiple choice  |
| `radio`          | Single choice in a group |
| `file`           | File selection           |
| `hidden`         | Hidden submitted value   |
| `submit`         | Submit form              |
| `reset`          | Reset form               |
| `button`         | Generic button           |

### **6.9.5. Text input**

```html
<label for="merchant-id">Merchant ID</label>

<input
    type="text"
    id="merchant-id"
    name="merchant_id"
    minlength="4"
    maxlength="20"
    required
>
```

### **6.9.6. Password input**

```html
<label for="password">Password</label>

<input
    type="password"
    id="password"
    name="password"
    autocomplete="current-password"
    required
>
```

For a new password field:

```html
<input
    type="password"
    name="new_password"
    autocomplete="new-password"
>
```

The browser conceals the displayed value, but the value is still accessible to page scripts and submitted data handling. It should never be logged or stored in plaintext on the server.

### **6.9.7. Number input**

```html
<label for="amount">Amount</label>

<input
    type="number"
    id="amount"
    name="amount"
    min="1"
    max="1000000"
    step="1"
    required
>
```

For a payment form, remember that browser number controls are not appropriate for every numeric business identifier. Merchant IDs, terminal IDs, and telephone numbers are identifiers, not quantities.

For currency amounts, define a consistent representation and precision policy. Do not depend on floating-point input values as the authoritative financial representation.

### **6.9.8. Date and time inputs**

```html
<label for="transaction-date">
    Transaction Date
</label>

<input
    id="transaction-date"
    name="transaction_date"
    type="date"
>
```

Time:

```html
<input
    type="time"
    name="transaction_time"
>
```

Local date and time:

```html
<input
    type="datetime-local"
    name="transaction_datetime"
>
```

A `datetime-local` control does not itself contain a time-zone offset. When submitting date/time information to a backend, define how the time zone is interpreted.

### **6.9.9. Checkbox**

```html
<label>
    <input
        type="checkbox"
        name="terms_accepted"
        value="yes"
        required
    >

    I accept the terms and conditions.
</label>
```

### **6.9.10. Radio buttons**

```html
<fieldset>
    <legend>Transaction Type</legend>

    <label>
        <input
            type="radio"
            name="transaction_type"
            value="purchase"
            checked
        >
        Purchase
    </label>

    <label>
        <input
            type="radio"
            name="transaction_type"
            value="refund"
        >
        Refund
    </label>

    <label>
        <input
            type="radio"
            name="transaction_type"
            value="void"
        >
        Void
    </label>
</fieldset>
```

Radio inputs with the same name form a selection group.

### **6.9.11. Select**

```html
<label for="currency">Currency</label>

<select id="currency" name="currency">
    <option value="">Select currency</option>
    <option value="NPR">Nepalese Rupee</option>
    <option value="USD">US Dollar</option>
    <option value="EUR">Euro</option>
</select>
```

For grouping:

```html
<select name="acquirer">
    <optgroup label="Domestic">
        <option value="bank-a">Bank A</option>
        <option value="bank-b">Bank B</option>
    </optgroup>

    <optgroup label="International">
        <option value="network-a">Network A</option>
    </optgroup>
</select>
```

### **6.9.12. Textarea**

```html
<label for="remarks">Remarks</label>

<textarea
    id="remarks"
    name="remarks"
    rows="5"
    maxlength="500"
></textarea>
```

### **6.9.13. Buttons**

```html
<button type="submit">Submit</button>

<button type="reset">Reset</button>

<button type="button">Refresh</button>
```

When a `<button>` is inside a form, its default type is generally submit. Specify `type` explicitly to avoid accidental form submissions.

### **6.9.14. File upload**

```html
<form
    action="/api/documents"
    method="post"
    enctype="multipart/form-data"
>
    <label for="document">Upload Document</label>

    <input
        type="file"
        id="document"
        name="document"
        accept=".pdf,.png,.jpg"
        required
    >

    <button type="submit">Upload</button>
</form>
```

The `accept` attribute is a file-picker hint, not a security control. The server must validate file content, size, type, storage location, and access permissions.

## **6.10. Form grouping, validation, and submission**

### **6.10.1. Fieldset and legend**

Use `<fieldset>` to group related form controls.

```html
<fieldset>
    <legend>Merchant Information</legend>

    <label for="merchant-name">Name</label>
    <input id="merchant-name" name="merchant_name">

    <label for="merchant-email">Email</label>
    <input id="merchant-email" name="merchant_email" type="email">
</fieldset>
```

This gives the group a meaningful label.

### **6.10.2. Built-in constraint validation**

HTML provides native validation attributes:

| Attribute   | Purpose                      |
| ----------- | ---------------------------- |
| `required`  | Require a value              |
| `min`       | Minimum numeric/date value   |
| `max`       | Maximum numeric/date value   |
| `minlength` | Minimum string length        |
| `maxlength` | Maximum string length        |
| `step`      | Allowed numeric increments   |
| `pattern`   | Pattern constraint           |
| `type`      | Type-specific validity rules |

Example:

```html
<form>
    <label for="email">Email</label>

    <input
        id="email"
        name="email"
        type="email"
        required
    >

    <label for="amount">Amount</label>

    <input
        id="amount"
        name="amount"
        type="number"
        min="1"
        max="100000"
        required
    >

    <button type="submit">Submit</button>
</form>
```

The browser checks applicable constraints before normal form submission.

However, client-side validation is not a security boundary. Users can modify HTML, disable JavaScript, or send requests directly. The server must independently validate all submitted data.

### **6.10.3. Constraint Validation API**

JavaScript can interact with browser validation:

```html
<form id="merchant-form">
    <label for="merchant-code">Merchant Code</label>

    <input
        id="merchant-code"
        name="merchant_code"
        required
        minlength="5"
    >

    <button type="submit">Submit</button>
</form>

<script>
    const form = document.querySelector("#merchant-form");

    form.addEventListener("submit", (event) => {
        if (!form.checkValidity()) {
            event.preventDefault();
            form.reportValidity();
        }
    });
</script>
```

Useful methods and properties include:

```js
input.checkValidity();
input.reportValidity();
input.setCustomValidity("Please enter a valid value.");
input.validity.valid;
input.validationMessage;
```

Always clear a custom error when the condition is corrected:

```js
input.setCustomValidity("");
```

### **6.10.4. Accessible error reporting**

When an application detects an error, it should:

- Identify the invalid control.
- Describe the problem in text.
- Associate the message with the control.
- Explain how to correct the value where possible.
- Make the error discoverable to keyboard and assistive-technology users.

Example:

```html
<label for="merchant-email">
    Merchant Email
</label>

<input
    id="merchant-email"
    name="merchant_email"
    type="email"
    aria-describedby="email-error"
    aria-invalid="true"
>

<p id="email-error">
    Enter a valid merchant email address.
</p>
```

The `aria-invalid` attribute should reflect the control's actual state. Do not mark a valid field as invalid.

WCAG 2.2 includes requirements for identifying input errors, providing labels and instructions, and supplying known correction suggestions.

## **6.11. Media and embedded content**

HTML supports native embedding of images, audio, video, and external documents.

## **6.11.1. Images**

```html
<img
    src="/assets/merchant-logo.png"
    alt="Merchant logo"
    width="200"
    height="100"
>
```

Important attributes:

| Attribute       | Purpose                     |
| --------------- | --------------------------- |
| `src`           | Image source                |
| `alt`           | Alternative text            |
| `width`         | Intrinsic width             |
| `height`        | Intrinsic height            |
| `loading`       | Loading behavior            |
| `decoding`      | Image decoding hint         |
| `srcset`        | Alternative image resources |
| `sizes`         | Expected display sizes      |
| `fetchpriority` | Fetch priority hint         |

### **Alternative text**

Alternative text communicates the image's purpose to users who cannot perceive the image.

Informative image:

```html
<img
    src="/assets/pos-terminal.jpg"
    alt="VB90 payment terminal displaying an approved transaction"
>
```

Decorative image:

```html
<img src="/assets/decorative-divider.svg" alt="">
```

Do not put irrelevant or excessively long descriptions into `alt`.

### **Responsive images**

```html
<img
    src="/images/terminal-800.jpg"
    srcset="
        /images/terminal-400.jpg 400w,
        /images/terminal-800.jpg 800w,
        /images/terminal-1200.jpg 1200w
    "
    sizes="
        (max-width: 600px) 100vw,
        (max-width: 1000px) 50vw,
        400px
    "
    alt="Payment terminal"
    width="800"
    height="600"
>
```

This lets the browser select an appropriate resource based on viewport and layout information.

For art direction, use `<picture>`:

```html
<picture>
    <source
        media="(max-width: 600px)"
        srcset="/images/mobile-banner.webp"
    >

    <source
        type="image/avif"
        srcset="/images/banner.avif"
    >

    <img
        src="/images/banner.jpg"
        alt="Payment management platform"
        width="1200"
        height="400"
    >
</picture>
```

### **Image loading**

For images below the initial viewport:

```html
<img
    src="/images/report-chart.webp"
    alt="Monthly transaction report"
    loading="lazy"
    decoding="async"
>
```

Do not lazy-load the main image likely to determine initial visual loading performance. Use resource prioritization deliberately. The `fetchpriority` attribute can signal that an image or other resource deserves higher or lower fetch priority.

## **6.11.2. Audio**

```html
<audio controls>
    <source src="/audio/notification.mp3" type="audio/mpeg">
    <source src="/audio/notification.ogg" type="audio/ogg">

    Your browser does not support audio playback.
</audio>
```

The browser chooses a supported source.

For automated notification or voice interfaces, consider user-activation restrictions and provide appropriate controls.

## **6.11.3. Video**

```html
<video
    controls
    width="800"
    poster="/images/tutorial-cover.jpg"
>
    <source src="/videos/tutorial.mp4" type="video/mp4">
    <source src="/videos/tutorial.webm" type="video/webm">

    Your browser does not support video playback.
</video>
```

Useful attributes:

- `controls`
- `autoplay`
- `muted`
- `loop`
- `playsinline`
- `poster`
- `preload`
- `width`
- `height`

Avoid autoplaying unmuted media. Give users control over playback.

## **6.11.4. Captions and subtitles**

Use `<track>` for timed text tracks:

```html
<video controls>
    <source src="/videos/training.mp4" type="video/mp4">

    <track
        kind="captions"
        src="/captions/training-en.vtt"
        srclang="en"
        label="English"
        default
    >
</video>
```

Caption files commonly use WebVTT (`.vtt`).

Captions are especially valuable for accessibility and users in environments where audio cannot be played.

## **6.11.5. Iframes**

An iframe embeds another browsing context.

```html
<iframe
    src="https://example.com/report"
    title="External transaction report"
    loading="lazy"
    width="800"
    height="600"
></iframe>
```

Always provide an informative `title`.

For untrusted embedded content, use sandbox restrictions:

```html
<iframe
    src="https://external.example"
    title="External application"
    sandbox
    loading="lazy"
></iframe>
```

Grant only the required capabilities:

```html
<iframe
    src="https://external.example"
    title="External application"
    sandbox="allow-forms allow-scripts"
></iframe>
```

Sandbox tokens should be chosen according to the actual functionality required. In particular, combining `allow-scripts` with `allow-same-origin` for same-origin untrusted content can undermine the intended isolation. Use an appropriately separated origin for higher-risk embedded content.

## **6.12. Native interactive HTML elements**

HTML has built-in interactive elements that can reduce the need for custom JavaScript components.

### **6.12.1. Details and summary**

A disclosure widget:

```html
<details>
    <summary>Transaction Details</summary>

    <p>Transaction ID: TXN-100001</p>
    <p>Status: APPROVED</p>
</details>
```

Expanded by default:

```html
<details open>
    <summary>Additional Information</summary>
    <p>Merchant information...</p>
</details>
```

Useful for:

- FAQ sections.
- Expandable metadata.
- Additional transaction details.
- Documentation.
- Settings panels.

### **6.12.2. Dialog**

The `<dialog>` element provides native dialog behavior.

```html
<dialog id="confirm-dialog">
    <h2>Confirm Operation</h2>

    <p>Do you want to suspend this merchant?</p>

    <form method="dialog">
        <button value="cancel">Cancel</button>
        <button value="confirm">Confirm</button>
    </form>
</dialog>
```

Show it using JavaScript:

```html
<button id="open-dialog" type="button">
    Suspend Merchant
</button>

<script>
    const dialog = document.querySelector("#confirm-dialog");
    const openButton = document.querySelector("#open-dialog");

    openButton.addEventListener("click", () => {
        dialog.showModal();
    });
</script>
```

Close it:

```js
dialog.close();
```

The dialog can return a result:

```js
dialog.addEventListener("close", () => {
    console.log(dialog.returnValue);
});
```

The `showModal()` method presents a modal dialog and provides browser-managed modal behavior. Provide a clear closing route, especially for keyboard and touch users.

### **6.12.3. Popover API**

The Popover API provides native popover behavior for non-modal overlays.

Example:

```html
<button popovertarget="help-popover">
    Help
</button>

<div id="help-popover" popover>
    <p>Enter the registered merchant identifier.</p>
</div>
```

The browser manages the popover's showing and hiding behavior.

Useful for:

- Small help panels.
- Contextual information.
- Menus.
- Tooltips.
- Lightweight floating interfaces.

A popover is not automatically a modal dialog. Use `<dialog>` for modal workflows that require the user's attention and interaction before continuing.

### **6.12.4. Meter and progress**

`<progress>` represents task progress:

```html
<label for="upload-progress">Upload Progress</label>

<progress
    id="upload-progress"
    value="65"
    max="100"
>
    65%
</progress>
```

`<meter>` represents a measurement within a known range:

```html
<label for="system-load">System Load</label>

<meter
    id="system-load"
    min="0"
    max="100"
    low="30"
    high="80"
    optimum="20"
    value="65"
>
    65%
</meter>
```

Use the correct element according to its meaning.

## **6.13. Global attributes**

Global attributes can be applied to many HTML elements.

| Attribute         | Description                                          |
| ----------------- | ---------------------------------------------------- |
| `id`              | Element identity                                     |
| `class`           | CSS classification                                   |
| `style`           | Inline CSS                                           |
| `title`           | Advisory information                                 |
| `lang`            | Language                                             |
| `dir`             | Text direction                                       |
| `hidden`          | Content is not currently displayed                   |
| `tabindex`        | Keyboard focus behavior                              |
| `contenteditable` | User-editable content                                |
| `draggable`       | Drag behavior                                        |
| `spellcheck`      | Spell-check behavior                                 |
| `translate`       | Translation behavior                                 |
| `accesskey`       | Keyboard shortcut hint                               |
| `inert`           | Subtree excluded from ordinary interaction and focus |
| `data-*`          | Application-specific data                            |
| `aria-*`          | Accessibility metadata                               |

### **6.13.1. ID**

```html
<section id="merchant-profile">
    ...
</section>
```

IDs should be unique within a document.

### **6.13.2. Class**

```html
<div class="merchant-card active">
    ...
</div>
```

An element may have multiple space-separated classes.

### **6.13.3. Data attributes**

```html
<button
    data-merchant-id="1001"
    data-action="suspend"
>
    Suspend
</button>
```

Access through JavaScript:

```js
const button = document.querySelector("button");

console.log(button.dataset.merchantId);
console.log(button.dataset.action);
```

`data-*` attributes are appropriate for small custom metadata associated with an element. They are not a secure storage mechanism.

### **6.13.4. Hidden**

```html
<div hidden>
    This content is hidden.
</div>
```

The hidden state should reflect the intended user-interface state. Do not use it as an access-control mechanism: hidden content remains part of the delivered document and may be inspectable.

### **6.13.5. Contenteditable**

```html
<p contenteditable="true">
    Edit this text.
</p>
```

This creates an editable region.

It is useful for rich-text interfaces, but a production editor requires careful handling of user input, selection, content validation, and safe rendering.

### **6.13.6. Tabindex**

```html
<button tabindex="0">Normal keyboard focus</button>
```

Typical values:

- `0`: Included in normal sequential keyboard navigation.
- `-1`: Programmatically focusable but not normally in the tab sequence.
- Positive numbers: Generally avoid because they create custom and often confusing focus order.

Do not make generic elements interactive with `tabindex` alone. Use native controls where possible.

### **6.13.7. Inert**

The `inert` attribute makes a subtree unavailable for ordinary user interaction and focus navigation.

```html
<div inert>
    <button>Temporarily unavailable</button>
</div>
```

It can be useful when managing modal interfaces or temporarily disabling background content. It should not be confused with security or authorization.

## **6.14. Browser parsing and the DOM**

HTML source is not the same thing as the DOM (Document Object Model).

The browser parses markup and constructs a tree of nodes representing the document.

### **6.14.1. Example**

HTML:

```html
<body>
    <main>
        <h1>Dashboard</h1>
        <p>Welcome.</p>
    </main>
</body>
```

Conceptual DOM:

```
Document
└── html
    ├── head
    └── body
        └── main
            ├── h1
            │   └── "Dashboard"
            └── p
                └── "Welcome."
```

The DOM provides a programmable representation of the document.

### **6.14.2. DOM node types**

Important node types include:

- Document.
- Element.
- Text.
- Comment.
- DocumentFragment.

The DOM is defined by its own standard and extended by HTML's element and document interfaces.

### **6.14.3. Accessing DOM elements**

```js
const heading = document.querySelector("h1");

console.log(heading.textContent);
```

Multiple elements:

```js
const buttons = document.querySelectorAll("button");

buttons.forEach((button) => {
    console.log(button.textContent);
});
```

Other selection methods:

```js
document.getElementById("merchant-id");

document.querySelector(".merchant-card");

document.querySelectorAll("[data-action]");
```

### **6.14.4. Creating elements**

```js
const paragraph = document.createElement("p");

paragraph.textContent = "Transaction approved.";

document.querySelector("main").append(paragraph);
```

This creates an element and inserts it into the DOM.

### **6.14.5. HTML versus text insertion**

A critical security distinction:

```js
element.textContent = userInput;
```

This inserts user input as text.

By contrast:

```js
element.innerHTML = userInput;
```

This parses the string as HTML and can introduce executable or otherwise dangerous markup.

Never assign untrusted user input to `innerHTML` without an appropriate sanitization and Trusted Types strategy.

The same caution applies to `iframe.srcdoc`. The security guidance for untrusted embedded HTML recommends isolation and safe handling.

### **6.14.6. DOM events**

```html
<button id="refresh-button">
    Refresh
</button>

<script>
    const button = document.querySelector("#refresh-button");

    button.addEventListener("click", () => {
        console.log("Refresh requested");
    });
</script>
```

An event listener responds when an event occurs.

Common events include:

| Event              | Meaning                              |
| ------------------ | ------------------------------------ |
| `click`            | Pointer activation                   |
| `input`            | Input value changes                  |
| `change`           | Control value changes                |
| `submit`           | Form submission                      |
| `focus`            | Element gains focus                  |
| `blur`             | Element loses focus                  |
| `keydown`          | Keyboard key pressed                 |
| `keyup`            | Keyboard key released                |
| `pointerdown`      | Pointer pressed                      |
| `pointerup`        | Pointer released                     |
| `load`             | Resource loading complete            |
| `error`            | Resource or operation failure        |
| `DOMContentLoaded` | HTML parsing completed and DOM built |

Modern interactive applications commonly use `addEventListener()` rather than inline `onclick` attributes.

## **6.15. HTML and page loading**

A browser does much more than display HTML source. It processes resources, constructs the DOM, calculates styles, performs layout, paints, and composites the page.

### **6.15.1. Simplified rendering pipeline**

**HTML response**

**HTML parsing → DOM**

**CSS processing → CSSOM**

**Render tree**

**Layout → Paint → Composite**

**Rendered page**

This is a simplified conceptual model. Real browsers can interleave fetching, parsing, scripting, and rendering tasks.

### **6.15.2. Parser-blocking scripts**

A traditional script:

```html
<script src="/js/app.js"></script>
```

When encountered during HTML parsing, a classic script without suitable loading attributes can block further parsing while it is fetched and executed.

### **6.15.3. Defer**

```html
<script defer src="/js/app.js"></script>
```

A deferred classic external script:

- Downloads without blocking HTML parsing.
- Executes after HTML parsing completes.
- Preserves execution order relative to other deferred classic scripts.

This is appropriate for many traditional page scripts.

### **6.15.4. Async**

```html
<script async src="/js/analytics.js"></script>
```

An async script:

- Downloads without blocking parsing during the fetch.
- Executes as soon as it is ready.
- Does not guarantee execution order relative to other async scripts.

Useful for independent scripts where ordering is not required.

### **6.15.5. JavaScript modules**

```html
<script type="module" src="/src/main.js"></script>
```

JavaScript modules provide:

- Import and export.
- Module scope.
- Deferred execution behavior by default for normal external module scripts.
- Dependency resolution.
- Strict-mode semantics.

A module can import other modules:

```js
import { initializeDashboard } from "./dashboard.js";

initializeDashboard();
```

### **6.15.6. Comparison**

| Type            | Blocks HTML parsing during fetch? | Execution order                                |
| --------------- | --------------------------------- | ---------------------------------------------- |
| Classic script  | Normally yes                      | Document order                                 |
| `defer`         | No                                | Document order among deferred classic scripts  |
| `async`         | No during fetch                   | As soon as ready; order not guaranteed         |
| External module | No during fetch                   | Module dependency graph and deferred execution |

Use `defer` or modules for most application scripts rather than placing blocking scripts in the document head.

MDN documents the loading and execution differences between classic, async, deferred, and module scripts.

### **6.15.7. Resource hints**

HTML supports several resource hints.

```html
<link rel="preconnect" href="https://cdn.example.com">
```

Establishes an early connection to an origin.

```html
<link rel="dns-prefetch" href="//cdn.example.com">
```

Requests early DNS resolution.

```html
<link
    rel="preload"
    href="/assets/critical-font.woff2"
    as="font"
    type="font/woff2"
    crossorigin
>
```

Requests a resource early when it is known to be critical.

```html
<link rel="prefetch" href="/assets/next-page.js">
```

Hints that a resource may be useful for a future navigation.

Resource hints should be used based on measured bottlenecks rather than added indiscriminately.

## **6.16. Responsive HTML and mobile support**

Responsive design is primarily implemented through CSS, but HTML supplies important features that support it.

### **6.16.1. Viewport**

```html
<meta
    name="viewport"
    content="width=device-width, initial-scale=1"
>
```

### **6.16.2. Responsive image sources**

```html
<img
    src="/images/dashboard-800.jpg"
    srcset="
        /images/dashboard-400.jpg 400w,
        /images/dashboard-800.jpg 800w,
        /images/dashboard-1600.jpg 1600w
    "
    sizes="(max-width: 700px) 100vw, 70vw"
    alt="Payment dashboard"
    width="1600"
    height="900"
>
```

### **6.16.3. Picture art direction**

```html
<picture>
    <source
        media="(max-width: 600px)"
        srcset="/images/dashboard-mobile.jpg"
    >

    <img
        src="/images/dashboard-desktop.jpg"
        alt="Payment dashboard"
    >
</picture>
```

This allows different image compositions for different viewport conditions.

### **6.16.4. Mobile-friendly forms**

Use correct input types, labels, and autocomplete attributes to improve usability on mobile devices.

```html
<label for="phone">Phone Number</label>

<input
    id="phone"
    name="phone"
    type="tel"
    autocomplete="tel"
    inputmode="tel"
>
```

`inputmode` is a hint to the browser about the appropriate virtual keyboard.

## **6.17. Accessibility and inclusive HTML**

Accessibility should be considered a fundamental part of HTML development—not an optional enhancement.

A semantically correct document provides a foundation for assistive technologies.

The current WCAG 2.2 recommendation defines testable accessibility success criteria covering perceivability, operability, understandability, and robustness.


### **6.17.1. Accessibility principles**

| Principle      | Practical meaning                                                      |
| -------------- | ---------------------------------------------------------------------- |
| Perceivable    | Information must be available through suitable senses and alternatives |
| Operable       | Controls must be usable through supported input methods                |
| Understandable | Structure and interaction must be predictable                          |
| Robust         | Content should work with browsers and assistive technologies           |

### **6.17.2. Prefer native HTML**

Use native controls:

```html
<button type="button">Save</button>
```

Rather than:

```html
<div role="button" tabindex="0">
    Save
</div>
```

The native button already provides:

- Keyboard activation.
- Focus behavior.
- Accessible button semantics.
- Browser interaction behavior.

MDN recommends semantic native elements because they provide functionality and accessibility behavior that developers otherwise have to recreate.

### **6.17.3. Alternative text**

Meaningful images should have appropriate alternatives.

```html
<img
    src="/images/payment-terminal.png"
    alt="Payment terminal showing an approved transaction"
>
```

Decorative images should normally use empty alternative text:

```html
<img src="/images/decoration.svg" alt="">
```

### **6.17.4. Labels and form instructions**

```html
<label for="terminal-id">
    Terminal ID
</label>

<input
    id="terminal-id"
    name="terminal_id"
    required
    aria-describedby="terminal-help"
>

<p id="terminal-help">
    Enter the registered terminal identifier.
</p>
```

### **6.17.5. Landmark regions**

Use semantic landmarks:

```html
<header>...</header>

<nav aria-label="Primary navigation">
    ...
</nav>

<main>
    ...
</main>

<aside>
    ...
</aside>

<footer>
    ...
</footer>
```

These regions help users navigate the page using assistive technology.

### **6.17.6. Keyboard accessibility**

All interactive controls should be usable with a keyboard.

Users should be able to:

- Move through controls using Tab.
- Move backward using Shift + Tab.
- Activate buttons using Enter or Space as appropriate.
- Operate native controls using expected keyboard interaction.
- Identify which element currently has focus.

Do not remove browser focus indicators without providing an equally clear alternative.

### **6.17.7. ARIA**

ARIA stands for Accessible Rich Internet Applications.

It provides roles, states, and properties that communicate additional interface information to accessibility APIs.

Example:

```html
<button
    type="button"
    aria-expanded="false"
    aria-controls="menu-panel"
>
    Menu
</button>

<div id="menu-panel" hidden>
    ...
</div>
```

Important:

- Prefer native HTML semantics first.
- Add ARIA when the native element does not adequately communicate the required behavior.
- Keep ARIA states synchronized with actual interface state.
- Do not assign contradictory roles.
- Do not use ARIA as a replacement for correct markup.

### **6.17.8. Accessibility checklist**

- Document language is defined.
- Page title is meaningful.
- Headings reflect the document structure.
- Navigation and main regions use appropriate semantics.
- Images have suitable alternatives.
- Form controls have labels.
- Errors are described in text.
- All functions are keyboard-accessible.
- Focus indicators are visible.
- Tables use proper headers.
- Dialogs have a clear closing mechanism.
- Dynamic interface states are communicated.
- Color is not the only way to convey meaning.
- Zoom and text resizing remain usable.

## **6.18. HTML security**

HTML itself does not provide complete application security. It is part of a larger security architecture that includes browser enforcement, HTTP headers, server-side validation, JavaScript behavior, and backend authorization.

### **6.18.1. Cross-site scripting (XSS)**

XSS occurs when untrusted content is interpreted as executable or active content in a user's browser.

Dangerous example:

```js
const message = userInput;

document.querySelector("#output").innerHTML = message;
```

If `userInput` contains executable markup, this can introduce XSS.

Safer for plain text:

```js
document.querySelector("#output").textContent = userInput;
```

When rich HTML is genuinely required, use a maintained HTML sanitizer, a narrowly defined allowlist, and a Trusted Types strategy where supported.

### **6.18.2. Content Security Policy**

Content Security Policy (CSP) is an HTTP response-header mechanism that restricts which content sources and execution behaviors are permitted.

Illustrative policy:

```
Content-Security-Policy:
    default-src 'self';
    script-src 'self';
    style-src 'self';
    img-src 'self' data:;
    object-src 'none';
    base-uri 'self';
    frame-ancestors 'none';
```

This policy is only a starting point. Real applications must account for fonts, API endpoints, payment integrations, analytics, and other required resources.

Prefer delivering CSP through HTTP response headers, and test the policy before enforcing it in production.

### **6.18.3. Subresource Integrity**

Subresource Integrity allows a browser to verify that a fetched external script or stylesheet matches an expected cryptographic hash.

```html
<script
    src="https://cdn.example.com/library.min.js"
    integrity="sha384-EXAMPLE_HASH"
    crossorigin="anonymous"
></script>
```

The hash shown is illustrative and must be replaced with the real integrity value for the exact resource.

### **6.18.4. Iframe security**

Use:

- `sandbox` where appropriate.
- Restrictive permissions.
- Trusted origins.
- Appropriate CSP.
- Explicit iframe titles.
- Limited cross-origin communication.
- Origin validation when exchanging messages.

Never assume that an iframe is safe merely because it is visually embedded in your application.

### **6.18.5. HTTPS**

All production applications handling authentication, user input, or sensitive application data should use HTTPS.

HTML forms do not encrypt submitted data by themselves.

For example:

```html
<form action="https://api.example.com/login" method="post">
    ...
</form>
```

The actual security of the communication also depends on TLS configuration, server authentication, cookies, and backend protections.

### **6.18.6. CSRF**

Cross-site request forgery is not solved by HTML syntax or by choosing POST instead of GET.

For state-changing authenticated operations, implement server-side CSRF protections appropriate to the authentication model, such as anti-CSRF tokens and suitable cookie attributes.

### **6.18.7. Sensitive payment data**

A payment application should avoid putting sensitive payment information into:

- URLs.
- HTML comments.
- Hidden input fields without a clear need.
- `data-*` attributes.
- Client-side logs.
- Unprotected local storage.
- Browser error messages.
- Untrusted embedded documents.

Hidden elements and hidden form fields are not secret storage.

## **6.19. HTML metadata, SEO, and structured data**

Metadata describes the document and can influence how it is represented in browsers, search results, and social platforms.

### **6.19.1. Title**

```html
<title>Merchant Management | Example Fintech</title>
```

Use a specific title for each page.

### **6.19.2. Description**

```html
<meta
    name="description"
    content="Manage merchants, terminals, and payment operations."
>
```

### **6.19.3. Canonical URL**

```html
<link
    rel="canonical"
    href="https://example.com/merchants"
>
```

This identifies the preferred URL for a page in cases where multiple URLs represent similar content.

### **6.19.4. Open Graph metadata**

```html
<meta property="og:title" content="Merchant Management">
<meta property="og:description" content="Manage merchant operations.">
<meta property="og:type" content="website">
<meta property="og:url" content="https://example.com/merchants">
<meta property="og:image" content="https://example.com/preview.jpg">
```

These tags help define how a page is represented when shared through platforms that support Open Graph metadata.

### **6.19.5. Robots metadata**

```html
<meta name="robots" content="noindex, nofollow">
```

This expresses crawling and indexing instructions for compliant crawlers. It is not an authorization mechanism or security boundary.

### **6.19.6. Structured data**

Structured data can provide additional information about page content.

JSON-LD is a common format:

```html
<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "Organization",
  "name": "Example Fintech",
  "url": "https://example.com"
}
</script>
```

Structured data should accurately describe the visible and actual organization or content.

For internal dashboards and authenticated application pages, search-engine optimization is generally less important than document usability, security, and accessibility.

## **6.20. HTML Web APIs and associated browser capabilities**

HTML is closely connected to the wider Web Platform.

Some APIs are defined in the HTML Standard; others are specified separately but are routinely used in HTML applications.

### **6.20.1. Web Storage API**

The browser provides local storage and session storage.

**Local storage**

```js
localStorage.setItem("theme", "dark");

const theme = localStorage.getItem("theme");

localStorage.removeItem("theme");
```

**Session storage**

```js
sessionStorage.setItem("active-tab", "transactions");

const tab = sessionStorage.getItem("active-tab");
```

Comparison:

| Characteristic   | Local Storage                    | Session Storage                       |
| ---------------- | -------------------------------- | ------------------------------------- |
| Lifetime         | Persists across browser sessions | Normally limited to a page session    |
| Scope            | Origin                           | Origin and top-level browsing context |
| Storage model    | Key-value strings                | Key-value strings                     |
| Automatic expiry | No general TTL                   | Page-session lifecycle                |
| Appropriate for  | Non-sensitive preferences        | Temporary UI state                    |

Do not use browser storage as an authoritative record of transactions or authorization decisions.

### **6.20.2. Fetch API**

The Fetch API allows JavaScript to communicate with backend services.

```js
async function getMerchants() {
    const response = await fetch("/api/merchants");

    if (!response.ok) {
        throw new Error(
            `Request failed: ${response.status}`
        );
    }

    return response.json();
}
```

Submit data:

```js
async function createMerchant(merchant) {
    const response = await fetch("/api/merchants", {
        method: "POST",
        headers: {
            "Content-Type": "application/json"
        },
        body: JSON.stringify(merchant)
    });

    if (!response.ok) {
        throw new Error("Merchant creation failed");
    }

    return response.json();
}
```

Fetch, HTTP, and CORS concepts will be explored more deeply in the TypeScript and web-development sections.

### **6.20.3. History API**

The History API allows applications to manipulate browser session history.

```js
history.pushState(
    { page: "transactions" },
    "",
    "/transactions"
);
```

Replace the current history entry:

```js
history.replaceState(
    { page: "dashboard" },
    "",
    "/dashboard"
);
```

Listen for back and forward navigation:

```js
window.addEventListener("popstate", (event) => {
    console.log(event.state);
});
```

This forms part of the foundation for client-side routing.

However, an application that changes routes using the History API still needs server fallback behavior so that direct navigation and page refreshes work.

### **6.20.4. Geolocation API**

The browser can request a user's geographic location:

```js
navigator.geolocation.getCurrentPosition(
    (position) => {
        console.log(position.coords.latitude);
        console.log(position.coords.longitude);
    },
    (error) => {
        console.error(error.message);
    }
);
```

Geolocation requires user permission and a suitable secure context.

Do not request location without a clear product requirement and user-facing explanation.

### **6.20.5. Clipboard API**

```js
await navigator.clipboard.writeText("TXN-100001");
```

Use this in response to an appropriate user action and handle failures.

### **6.20.6. Drag and drop**

HTML includes drag-and-drop-related attributes and events.

```html
<div
    id="drop-zone"
    ondragover="event.preventDefault()"
    ondrop="handleDrop(event)"
>
    Drop a document here
</div>
```

A real implementation should use event listeners, validate file metadata and content, and provide a keyboard-accessible alternative.

### **6.20.7. Workers**

Web Workers run JavaScript in a background worker context, separate from the main document execution thread.

They are useful for expensive computations that should not block the user interface.

They do not directly manipulate the DOM.

### **6.20.8. Service Workers**

Service Workers can provide functionality such as:

- Offline caching.
- Background event handling.
- Network request interception.
- Progressive Web App support.
- Push-related capabilities.

They operate with restrictions and are generally available in secure contexts.

These are Web Platform APIs rather than merely HTML elements; they will be covered more deeply with JavaScript and TypeScript.

## **6.21. Web Components and HTML extensibility**

HTML supports a set of technologies for building reusable custom elements.

The principal Web Components technologies are:

1. Custom Elements.
2. Shadow DOM.
3. HTML templates.
4. Slots.

### **6.21.1. Custom elements**

A custom element defines a reusable element with application-specific behavior.

```html
<merchant-card></merchant-card>
```

JavaScript definition:

```js
class MerchantCard extends HTMLElement {
    connectedCallback() {
        this.innerHTML = `
            <article>
                <h2>Merchant Details</h2>
                <p>Custom merchant component.</p>
            </article>
        `;
    }
}

customElements.define(
    "merchant-card",
    MerchantCard
);
```

Custom element names must follow the custom-element naming rules, including containing a hyphen.

### **6.21.2. Template**

```html
<template id="merchant-template">
    <article class="merchant-card">
        <h2 class="merchant-name"></h2>
        <p class="merchant-status"></p>
    </article>
</template>
```

Templates contain markup that can be cloned and inserted later.

### **6.21.3. Shadow DOM**

Shadow DOM allows a component to encapsulate its internal DOM tree and associated styles.

```js
class StatusBadge extends HTMLElement {
    constructor() {
        super();

        const shadow = this.attachShadow({
            mode: "open"
        });

        shadow.innerHTML = `
            <style>
                span {
                    font-weight: bold;
                }
            </style>

            <span>
                <slot></slot>
            </span>
        `;
    }
}

customElements.define("status-badge", StatusBadge);
```

HTML:

```html
<status-badge>APPROVED</status-badge>
```

Shadow DOM improves encapsulation, but it is not a general security boundary.

### **6.21.4. When to use Web Components**

Useful when:

- Building reusable UI elements.
- Sharing components between applications.
- Creating framework-independent widgets.
- Encapsulating styles and structure.
- Providing custom controls.

For an Angular-based application, Angular components already provide a strong component architecture. Web Components are particularly helpful when a component must be distributed independently of Angular.

## **6.22. HTML validation and debugging**

Well-formed and conforming HTML is easier to maintain, test, and render consistently.

### **6.22.1. HTML validation**

Useful validators:

- [W3C Markup Validation Service](https://validator.w3.org/?utm_source=chatgpt.com)
- [Nu HTML Checker](https://validator.w3.org/nu/?utm_source=chatgpt.com)

They help detect:

- Invalid nesting.
- Missing required attributes.
- Duplicate IDs.
- Incorrect content models.
- Deprecated markup.
- Syntax problems.

Browsers repair many HTML syntax errors, so a page can appear visually correct despite non-conforming markup.

### **6.22.2. Browser developer tools**

Use browser developer tools to inspect:

| Tool                | Purpose                                                   |
| ------------------- | --------------------------------------------------------- |
| Elements            | Inspect and modify DOM                                    |
| Console             | View JavaScript errors                                    |
| Network             | Inspect resource requests                                 |
| Performance         | Analyze loading and runtime behavior                      |
| Accessibility       | Inspect accessibility properties                          |
| Application/Storage | Inspect browser storage and workers                       |
| Lighthouse          | Audit performance, accessibility, SEO, and best practices |

### **6.22.3. Testing**

A professional HTML workflow should include:

- HTML conformance validation.
- Accessibility testing.
- Keyboard interaction testing.
- Responsive viewport testing.
- Browser compatibility testing.
- Form validation testing.
- Screen-reader testing where practical.
- Security testing for user-generated content.
- Integration testing with backend endpoints.

Automated tools can identify many problems, but they do not replace testing with real users and assistive technologies.

## **6.23. Deprecated and obsolete HTML elements**

Old HTML code may contain elements and attributes that should not be used in new projects.

Examples:

| Legacy feature     | Modern approach                                        |
| ------------------ | ------------------------------------------------------ |
| `<font>`           | CSS typography                                         |
| `<center>`         | CSS layout                                             |
| `<big>`            | CSS font sizing                                        |
| `<strike>`         | `<s>` or `<del>` depending on meaning                  |
| `<marquee>`        | CSS animation, where appropriate                       |
| `<frame>`          | Modern document structure and iframe where appropriate |
| `<frameset>`       | Modern document structure                              |
| `<acronym>`        | `<abbr>`                                               |
| `<applet>`         | Modern web technologies                                |
| `bgcolor`          | CSS background                                         |
| `align` for layout | CSS layout                                             |

Example of outdated markup:

```html
<center>
    <font color="red" size="5">
        Important
    </font>
</center>
```

Modern equivalent:

```html
<p class="important-text">
    Important
</p>
```

```css
.important-text {
    color: red;
    font-size: 1.25rem;
    text-align: center;
}
```

Use semantic markup for meaning and CSS for presentation.

# **6.24. Professional HTML architecture**

HTML is often generated or managed by frameworks, but the underlying document should still follow the same semantic principles.

## **6.24.1. Recommended project structure**

For a server-rendered or relatively simple frontend:

```
frontend/
├── public/
│   ├── favicon.ico
│   ├── robots.txt
│   └── images/
│
├── src/
│   ├── pages/
│   │   ├── dashboard.html
│   │   ├── merchants.html
│   │   └── transactions.html
│   │
│   ├── components/
│   │   ├── navigation.html
│   │   ├── merchant-card.html
│   │   └── transaction-table.html
│   │
│   ├── styles/
│   ├── scripts/
│   └── assets/
│
└── README.md
```

This is illustrative. Angular and other modern frameworks organize templates inside their component architecture rather than necessarily using independent HTML files for every component.

## **6.24.2. Page architecture**

A typical dashboard:

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">

    <meta
        name="viewport"
        content="width=device-width, initial-scale=1"
    >

    <meta
        name="description"
        content="Payment operations dashboard."
    >

    <title>Payment Dashboard</title>

    <link rel="stylesheet" href="/assets/styles.css">

    <script
        type="module"
        src="/assets/main.js"
    ></script>
</head>

<body>
    <a href="#main-content" class="skip-link">
        Skip to main content
    </a>

    <header class="app-header">
        <h1>Payment Management</h1>

        <nav aria-label="Primary navigation">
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
        </nav>
    </header>

    <main id="main-content">
        <section aria-labelledby="overview-heading">
            <h2 id="overview-heading">Overview</h2>

            <div class="metrics">
                <article>
                    <h3>Transactions</h3>
                    <p>1,250</p>
                </article>

                <article>
                    <h3>Approved</h3>
                    <p>1,200</p>
                </article>

                <article>
                    <h3>Declined</h3>
                    <p>50</p>
                </article>
            </div>
        </section>

        <section aria-labelledby="recent-heading">
            <h2 id="recent-heading">Recent Transactions</h2>

            <table>
                <caption>Recent payment transactions</caption>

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
                </tbody>
            </table>
        </section>
    </main>

    <footer class="app-footer">
        <p>&copy; 2026 Example Fintech</p>
    </footer>
</body>
</html>
```

This structure provides:

- Semantic regions.
- Heading hierarchy.
- Meaningful navigation.
- A skip link.
- Accessible table structure.
- A clear division between content and presentation.

## **6.24.3. HTML in Angular**

Angular templates use HTML as the view layer and add Angular-specific syntax for binding, directives, components, and event handling.

Example:

```html
<section aria-labelledby="merchant-heading">
    <h2 id="merchant-heading">Merchants</h2>

    <button
        type="button"
        (click)="refreshMerchants()"
    >
        Refresh
    </button>

    <ul>
        <li *ngFor="let merchant of merchants">
            {{ merchant.name }}
        </li>
    </ul>
</section>
```

The HTML semantics remain important even when Angular controls rendering.

### **Angular template practices**

- Prefer native HTML elements.
- Use Angular components for reusable application behavior.
- Bind data using framework-supported mechanisms.
- Avoid arbitrary direct DOM manipulation.
- Use safe templating rather than building HTML strings.
- Maintain form labels and validation messages.
- Keep heading hierarchy and landmarks meaningful.
- Make interactive components keyboard accessible.

# **6.25. Complete reference: Merchant onboarding form**

This example combines semantic HTML, validation, accessibility, grouping, and form structure.

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">

    <meta
        name="viewport"
        content="width=device-width, initial-scale=1"
    >

    <title>Merchant Onboarding</title>
</head>

<body>
    <header>
        <h1>Merchant Management</h1>

        <nav aria-label="Primary navigation">
            <a href="/dashboard">Dashboard</a>
            <a href="/merchants">Merchants</a>
            <a href="/onboarding" aria-current="page">
                Onboarding
            </a>
        </nav>
    </header>

    <main>
        <h2>Merchant Onboarding</h2>

        <p>
            Register a new merchant in the payment platform.
        </p>

        <form
            action="/api/merchants"
            method="post"
        >
            <fieldset>
                <legend>Business Information</legend>

                <div>
                    <label for="business-name">
                        Business Name
                    </label>

                    <input
                        id="business-name"
                        name="business_name"
                        type="text"
                        autocomplete="organization"
                        minlength="2"
                        maxlength="150"
                        required
                    >
                </div>

                <div>
                    <label for="registration-number">
                        Registration Number
                    </label>

                    <input
                        id="registration-number"
                        name="registration_number"
                        type="text"
                        required
                    >
                </div>

                <div>
                    <label for="business-email">
                        Business Email
                    </label>

                    <input
                        id="business-email"
                        name="email"
                        type="email"
                        autocomplete="email"
                        required
                    >
                </div>

                <div>
                    <label for="business-phone">
                        Business Phone
                    </label>

                    <input
                        id="business-phone"
                        name="phone"
                        type="tel"
                        autocomplete="tel"
                        required
                    >
                </div>
            </fieldset>

            <fieldset>
                <legend>Merchant Configuration</legend>

                <div>
                    <label for="currency">Settlement Currency</label>

                    <select
                        id="currency"
                        name="currency"
                        required
                    >
                        <option value="">Select currency</option>
                        <option value="NPR">NPR</option>
                        <option value="USD">USD</option>
                    </select>
                </div>

                <div>
                    <label for="merchant-status">
                        Initial Status
                    </label>

                    <select
                        id="merchant-status"
                        name="status"
                        required
                    >
                        <option value="PENDING">Pending</option>
                        <option value="ACTIVE">Active</option>
                    </select>
                </div>
            </fieldset>

            <fieldset>
                <legend>Additional Information</legend>

                <label for="remarks">Remarks</label>

                <textarea
                    id="remarks"
                    name="remarks"
                    rows="4"
                    maxlength="500"
                ></textarea>
            </fieldset>

            <div>
                <button type="submit">
                    Register Merchant
                </button>

                <button type="reset">
                    Reset Form
                </button>
            </div>
        </form>
    </main>

    <footer>
        <p>&copy; 2026 Example Fintech</p>
    </footer>
</body>
</html>
```

**Production considerations:** the backend must authenticate the operator, authorize merchant creation, validate every field, apply business rules, enforce uniqueness constraints, and record the operation in an audit trail. HTML validation improves the user experience but does not replace these controls.

# **6.26. HTML best-practice checklist**

## **Document fundamentals**

- Use `<!DOCTYPE html>`.
- Use `<html lang="...">`.
- Declare UTF-8.
- Include viewport metadata.
- Give each page a meaningful title.
- Keep metadata in `<head>` and visible content in `<body>`.
- Validate HTML structure.

## **Semantics and structure**

- Prefer semantic elements over generic `<div>` elements.
- Use headings to describe document structure.
- Use `<main>` for primary content.
- Use `<nav>` for significant navigation.
- Use `<section>` for meaningful thematic sections.
- Use `<article>` for self-contained content.
- Use tables for actual tabular data.
- Use `<button>` for actions and `<a>` for navigation.

## **Forms**

- Associate controls with labels.
- Use appropriate input types.
- Use `name` for submitted controls.
- Add relevant autocomplete attributes.
- Use `fieldset` and `legend` to group related inputs.
- Provide accessible error messages.
- Specify button types.
- Validate data on the server.
- Use HTTPS for production submission.
- Implement CSRF protection where required.

## **Accessibility**

- Ensure keyboard access.
- Preserve visible focus indicators.
- Provide appropriate image alternatives.
- Use correct table headers.
- Maintain heading hierarchy.
- Communicate dynamic state changes.
- Use ARIA only when necessary.
- Test with assistive technology.

## **Performance**

- Specify image dimensions.
- Use responsive images.
- Lazy-load appropriate offscreen resources.
- Prioritize important initial resources.
- Avoid unnecessary blocking scripts.
- Use resource hints selectively.
- Test actual browser performance.

## **Security**

- Avoid unsafe HTML insertion.
- Treat user-controlled content as untrusted.
- Implement CSP.
- Use SRI for suitable external resources.
- Sandbox untrusted embedded content.
- Do not expose secrets in HTML.
- Do not depend on client-side validation for security.
- Do not use hidden form fields as authorization controls.

# **6.27. Practical HTML exercises**

The following exercises develop skills progressively.

### **Exercise 1 — Semantic document**

Create a professional documentation page with:

- Header.
- Navigation.
- Main.
- Three sections.
- Article.
- Aside.
- Footer.

Use a valid heading hierarchy.

### **Exercise 2 — Merchant dashboard**

Build a merchant dashboard containing:

- Merchant summary.
- Status indicators.
- A transaction table.
- A terminal list.
- A search region.
- Appropriate navigation.

Use semantic markup, not tables for page layout.

### **Exercise 3 — Form development**

Create a merchant registration form with:

- Business information.
- Contact information.
- Settlement configuration.
- File upload.
- Native validation.
- Accessible descriptions.

### **Exercise 4 — Accessible transaction table**

Build a transaction table with:

- Caption.
- Proper row and column headers.
- Transaction ID.
- Merchant.
- Amount.
- Currency.
- Status.
- Date/time.

Verify it using keyboard navigation and screen-reader inspection.

### **Exercise 5 — Responsive media**

Create a page with:

- Responsive images.
- Art direction using `<picture>`.
- Lazy-loaded images.
- Accessible alt text.
- Audio and video controls.
- Subtitles.

### **Exercise 6 — Interactive UI**

Implement:

- A native `<dialog>`.
- A disclosure using `<details>`.
- A non-modal popover.
- A form with native and custom validation.

### **Exercise 7 — DOM manipulation**

Using JavaScript:

- Read a form.
- Validate its contents.
- Create a DOM element.
- Update a status region.
- Handle submission.
- Avoid unsafe `innerHTML` insertion.

### **Exercise 8 — Security and validation**

Build a sample page that demonstrates:

- Safe text rendering.
- CSP configuration.
- A sandboxed iframe.
- External resource integrity.
- Server-side validation requirements.

# **6.28. Knowledge assessment**

You should be able to explain and implement the following concepts.

**HTML fundamentals**

1. What is HTML, and how does it differ from CSS and JavaScript?
2. What is the difference between an HTML element and an attribute?
3. What is the purpose of `<!DOCTYPE html>`?
4. What is the role of the `<head>` element?
5. What is the DOM?
6. What is the difference between void and non-void elements?
7. What are HTML content models?
8. What does the `lang` attribute do?

**Semantics**

9. What is the difference between `<section>`, `<article>`, and `<div>`?
10. When should `<nav>` be used?
11. What is the purpose of `<main>`?
12. Why should headings follow a logical hierarchy?
13. What is the difference between `<strong>` and `<b>`?
14. When should a table be used?
15. What is the difference between a link and a button?

**Forms**

16. What is the difference between GET and POST?
17. Why is the `name` attribute important?
18. How does `<label>` associate with a form control?
19. What is the purpose of `fieldset` and `legend`?
20. What is constraint validation?
21. Why is server-side validation still required?
22. What is the difference between `disabled` and `readonly`?
23. What does `multipart/form-data` do?

**Browser and performance**

24. How does the browser construct the DOM?
25. What is the difference between `async` and `defer`?
26. What are JavaScript modules?
27. What does `srcset` do?
28. Why should image dimensions be specified?
29. What does `loading="lazy"` do?
30. What is the purpose of preload and preconnect?

**Accessibility**

31. What are semantic landmarks?
32. What is alternative text?
33. Why are native buttons preferable to clickable `<div>` elements?
34. What is ARIA?
35. How should form errors be communicated?
36. What does keyboard accessibility mean?

**Security**

37. What is XSS?
38. Why is `textContent` generally safer than assigning untrusted strings to `innerHTML`?
39. What does CSP do?
40. What is Subresource Integrity?
41. Why should untrusted iframes be sandboxed?
42. Why are hidden form fields not security controls?

**Professional development**

43. How does Angular use HTML?
44. What are Web Components?
45. What is Shadow DOM?
46. What is the purpose of an HTML validator?
47. What would you inspect in browser developer tools?
48. How would you design an accessible, secure merchant onboarding form?

## **6.29. Further reading and official references**

| Resource                                                                                                                                                            | What to study                                          |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------ |
| [WHATWG HTML Living Standard](https://html.spec.whatwg.org/multipage/index.html?utm_source=chatgpt.com)                                                             | Authoring requirements, parsing, elements, forms, APIs |
| [MDN HTML elements reference](https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Elements?utm_source=chatgpt.com)                                          | Complete HTML element reference                        |
| [MDN document structuring](https://developer.mozilla.org/en-US/docs/Learn_web_development/Core/Structuring_content/Structuring_documents?utm_source=chatgpt.com)    | Semantic document architecture                         |
| [MDN HTML forms](https://developer.mozilla.org/en-US/docs/Learn_web_development/Core/Structuring_content/HTML_forms?utm_source=chatgpt.com)                         | Form controls, semantics, usability                    |
| [MDN constraint validation](https://developer.mozilla.org/en-US/docs/Web/HTML/Guides/Constraint_validation?utm_source=chatgpt.com)                                  | Native form validation                                 |
| [W3C WCAG 2.2](https://www.w3.org/TR/wcag/?utm_source=chatgpt.com)                                                                                                  | Accessibility requirements                             |
| [MDN script element](https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Elements/script?utm_source=chatgpt.com)                                            | Script loading and execution                           |
| [MDN dialog element](https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Elements/dialog?utm_source=chatgpt.com)                                            | Native dialogs and popovers                            |
| [MDN iframe element](https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Elements/iframe?utm_source=chatgpt.com)                                            | Embedded documents and sandboxing                      |
| [OWASP HTML5 Security Cheat Sheet](https://github.com/OWASP/CheatSheetSeries/blob/master/cheatsheets/HTML5_Security_Cheat_Sheet.md?plain=1\&utm_source=chatgpt.com) | Browser-side security practices                        |
| [web.dev Learn HTML](https://web.dev/learn/html/?utm_source=chatgpt.com)                                                                                            | Guided practical HTML learning                         |