# **TypeScript**

## **1. Introduction to TypeScript**

**TypeScript (TS)** is a strongly typed programming language built on JavaScript. It adds a static type system, type inference, interfaces, generics, advanced type manipulation, and improved development tooling to JavaScript.

TypeScript is designed to make JavaScript development more predictable, maintainable, and scalable, particularly in large applications and codebases maintained by multiple developers.

It is particularly useful for:

- Enterprise frontend applications.
- Angular applications.
- Node.js backend services.
- REST and GraphQL API clients.
- Distributed application interfaces.
- Large component-based systems.
- Shared libraries and SDKs.
- Data transformation and validation.
- Financial and payment applications.

### **8.1.1. TypeScript is JavaScript with an additional type system**

TypeScript is largely a superset of JavaScript.

Valid JavaScript is generally valid TypeScript, although TypeScript may report errors depending on the compiler configuration.

JavaScript:

```js
function calculateTotal(amount, tax) {
    return amount + tax;
}

const total = calculateTotal(100, 15);
```

TypeScript:

```ts
function calculateTotal(
    amount: number,
    tax: number
): number {
    return amount + tax;
}

const total = calculateTotal(100, 15);
```

The TypeScript version explicitly describes the function's input and output types.

The compiler can detect mistakes before the application runs:

```js
calculateTotal("100", 15);
// Error: string is not assignable to number.
```

### **8.1.2. TypeScript compilation**

Browsers and ordinary JavaScript runtimes execute JavaScript, not TypeScript syntax.

Type annotations and other TypeScript-specific constructs are removed or transformed during compilation.

Conceptually:

**TypeScript source**

.ts / .tsx

**Type checking and transformation**

Compiler, bundler, or runtime tooling

**JavaScript output**

.js / bundled JavaScript

**JavaScript runtime**

Browser / Node.js / other runtime

Example TypeScript:

```ts
function greet(name: string): string {
    return `Hello, ${name}`;
}
```

Conceptual JavaScript output:

```js
function greet(name) {
    return `Hello, ${name}`;
}
```

The type annotation does not normally become a runtime check.

This distinction is fundamental:

> TypeScript verifies many properties of a program before execution. It does not automatically validate external data while the application is running.

The official TypeScript Handbook describes TypeScript as a static type checker for JavaScript programs.

### **8.1.3. TypeScript versus JavaScript**

| Characteristic                         | JavaScript                               | TypeScript                                  |
| -------------------------------------- | ---------------------------------------- | ------------------------------------------- |
| Runtime                                | JavaScript runtime                       | JavaScript runtime                          |
| Static type checking                   | No built-in static type system           | Yes                                         |
| Type inference                         | Runtime dynamic behavior                 | Static type inference                       |
| Interfaces                             | No TypeScript-style interfaces           | Yes                                         |
| Generics                               | No static generics                       | Yes                                         |
| Type aliases                           | No                                       | Yes                                         |
| Compilation                            | Usually runs directly or through tooling | Commonly transformed into JavaScript        |
| Tooling                                | Broad ecosystem                          | Enhanced static analysis and editor support |
| Runtime overhead from type annotations | Not applicable                           | Type annotations are erased                 |
| Ecosystem                              | Native web language                      | Builds on JavaScript ecosystem              |

### **8.1.4. TypeScript versus other statically typed languages**

You already work with languages such as C and Rust. Some ideas will feel familiar:

| Concept                 | Rust                          | TypeScript                                  |
| ----------------------- | ----------------------------- | ------------------------------------------- |
| Static type checking    | Yes                           | Yes                                         |
| Type inference          | Yes                           | Yes                                         |
| Structs                 | `struct`                      | Object types / classes                      |
| Enumerations            | `enum`                        | `enum` / union types                        |
| Generics                | Yes                           | Yes                                         |
| Traits / interfaces     | Traits                        | Interfaces                                  |
| Result-based errors     | `Result<T, E>`                | Commonly unions, exceptions, result objects |
| Ownership and borrowing | Yes                           | No equivalent ownership system              |
| Memory safety model     | Compile-time ownership system | Managed JavaScript runtime                  |
| Runtime                 | Native/WASM                   | JavaScript runtime                          |

TypeScript does not provide Rust's ownership and borrowing guarantees. Its type system is primarily about describing and checking JavaScript values.

## **8.2. TypeScript versions and modern ecosystem**

TypeScript's development has entered an important transition.



Current stable release

**TypeScript 7.0.2**



Version status checked November 26, 2026.

The npm registry currently identifies TypeScript 7.0.2 as the `latest` release and TypeScript 7.1.0 as a beta release.


### **8.2.1. TypeScript 7.0 and the native compiler**

TypeScript 7.0 is a major implementation change.

Historically, the TypeScript compiler and language service were implemented in TypeScript and executed using JavaScript runtimes.

TypeScript 7.0 introduces a native implementation written in Go.

The TypeScript team's July 8, 2026 announcement reports approximately 8–12 times faster full-build times in several tested large codebases, compared with TypeScript 6.0. Actual improvements depend on the project and hardware.



Important implications:

- Faster type checking and compilation.
- Parallelized compiler operations.
- Improved editor responsiveness.
- Better performance on large projects.
- Potential changes for tools that interact directly with compiler internals.

An important compatibility detail: the initial TypeScript 7.0 release did not ship the traditional compiler API. Microsoft documented running TypeScript 7.0 alongside the TypeScript 6.0 API for tooling that depends on it, with a new API expected in TypeScript 7.1.


Therefore, do not assume every plugin, build tool, framework, or compiler integration can be upgraded to TypeScript 7 simply because it is the latest stable package.

### **8.2.2. Angular compatibility matters**

Angular publishes an explicit compatibility table for Angular, Node.js, TypeScript, and RxJS.

The current Angular compatibility table lists:

| Angular version   | Required TypeScript range |
| ----------------- | ------------------------- |
| Angular 22.x      | `>=6.0.0 <6.1.0`          |
| Angular 21.x      | `>=5.9.0 <6.0.0`          |
| Angular 20.2/20.3 | `>=5.8.0 <6.0.0`          |

Consequently, TypeScript 7.0 is not within Angular 22's currently listed TypeScript range. Follow the compatibility requirements of your actual Angular version rather than automatically installing the newest TypeScript release.


### **8.2.3. TypeScript ecosystem**

**TypeScript language and type system**

**Frameworks**

Angular, React, Vue, Svelte

**Backend**

Node.js, NestJS, Express, Fastify

**Build tools**

TypeScript compiler, Vite, esbuild, bundlers

**Quality**

ESLint, Prettier, tests, type checking

**Data validation**

Zod, Valibot, Ajv, JSON Schema

**API contracts**

OpenAPI, generated clients, schema types

Useful official resources:

- [TypeScript Handbook](https://www.typescriptlang.org/docs/handbook/?utm_source=chatgpt.com)
- [TypeScript official blog](https://devblogs.microsoft.com/typescript/?utm_source=chatgpt.com)
- [TypeScript Playground](https://www.typescriptlang.org/play/?utm_source=chatgpt.com)

# **8.3. Setting up a TypeScript development environment**

### **8.3.1. Prerequisites**

For a typical TypeScript application, you need:

- Node.js.
- npm, pnpm, or Yarn.
- A code editor.
- TypeScript compiler or compatible framework tooling.
- A JavaScript runtime for execution.
- Build and test tooling appropriate to the application.

Check versions:

```
node --version
npm --version
```

Check the installed TypeScript compiler:

```
npx tsc --version
```

### **8.3.2. Create a project**

```
mkdir typescript-project
cd typescript-project

npm init -y
npm install --save-dev typescript
```

Create a TypeScript configuration:

```
npx tsc --init
```

Install a runtime development tool if you want to execute TypeScript without manually compiling each time:

```
npm install --save-dev tsx
```

### **8.3.3. Project structure**

```
typescript-project/
├── src/
│   ├── index.ts
│   ├── types/
│   │   └── merchant.ts
│   ├── services/
│   │   └── merchant-service.ts
│   └── utils/
│       └── validation.ts
│
├── tests/
│
├── dist/
│
├── package.json
└── tsconfig.json
```

### **8.3.4. First program**

`src/index.ts`:

```js
const applicationName: string = "Payment Operations";

function greet(name: string): string {
    return `Welcome to ${name}`;
}

console.log(greet(applicationName));
```

Compile:

```
npx tsc
```

Run compiled JavaScript according to the runtime module configuration.

For development with `tsx`:

```
npx tsx src/index.ts
```

The `tsx` tool is an execution/transformation tool; it should not replace the type-checking step. Run the TypeScript compiler or an equivalent type-checking command separately.

# **8.4. TypeScript configuration — tsconfig.json**

The `tsconfig.json` file controls TypeScript project behavior.

It determines:

- Which files belong to a project.
- The language and library features available to the type checker.
- The JavaScript language target.
- Module output and resolution.
- Type-checking strictness.
- Source map generation.
- Declaration file generation.
- Output directories.
- Build performance settings.

### **8.4.1. Basic configuration**

```json
{
  "compilerOptions": {
    "target": "ES2022",
    "module": "ESNext",
    "moduleResolution": "Bundler",

    "strict": true,

    "noEmit": true,

    "skipLibCheck": true,
    "forceConsistentCasingInFileNames": true
  },

  "include": ["src"]
}
```

This is an illustrative configuration for a bundler-managed frontend project. Node.js applications need an appropriate Node module configuration.

### **8.4.2. Important compiler options**

| Option                       | Purpose                                                                          |
| ---------------------------- | -------------------------------------------------------------------------------- |
| `target`                     | JavaScript syntax target                                                         |
| `module`                     | JavaScript module format                                                         |
| `moduleResolution`           | How imported modules are resolved                                                |
| `strict`                     | Enables strict type-checking options                                             |
| `noEmit`                     | Prevents compiler output                                                         |
| `outDir`                     | Compiled output directory                                                        |
| `rootDir`                    | Source root                                                                      |
| `sourceMap`                  | Generates source maps                                                            |
| `declaration`                | Generates `.d.ts` declaration files                                              |
| `declarationMap`             | Maps declaration files to source                                                 |
| `esModuleInterop`            | Improves interoperability with CommonJS modules                                  |
| `skipLibCheck`               | Skips checking declaration files                                                 |
| `isolatedModules`            | Restricts constructs that cannot be processed safely by single-file transformers |
| `noImplicitAny`              | Reports inferred implicit `any`                                                  |
| `strictNullChecks`           | Models null and undefined explicitly                                             |
| `noImplicitReturns`          | Checks that all paths return a value                                             |
| `noFallthroughCasesInSwitch` | Detects switch fallthrough                                                       |
| `noUnusedLocals`             | Reports unused local variables                                                   |
| `noUnusedParameters`         | Reports unused function parameters                                               |

The `strict` option enables a family of stricter checks. Future compiler releases may introduce additional strict checks, so upgrades can reveal errors that previously went undetected.


### **8.4.3. Recommended strict options**

A strong baseline:

```json
{
  "compilerOptions": {
    "strict": true,
    "noUncheckedIndexedAccess": true,
    "exactOptionalPropertyTypes": true,
    "noImplicitOverride": true,
    "noFallthroughCasesInSwitch": true,
    "noImplicitReturns": true
  }
}
```

What these settings do:

`noUncheckedIndexedAccess`

Makes indexed access more honest because an index may not exist.

```js
const names = ["Alice", "Bob"];

const name = names[10];
// string | undefined
```

`exactOptionalPropertyTypes`

Distinguishes an absent optional property from a property explicitly set to `undefined`, subject to the declared type.

`noImplicitOverride`

Requires explicit `override` when a subclass replaces a base-class member.

These are useful for larger applications where implicit assumptions can become maintenance problems.

### **8.4.4. Frontend versus Node.js configuration**

Frontend bundler application:

```json
{
  "compilerOptions": {
    "target": "ES2022",
    "module": "ESNext",
    "moduleResolution": "Bundler",
    "strict": true,
    "noEmit": true
  }
}
```

Node.js application:

```json
{
  "compilerOptions": {
    "target": "ES2022",
    "module": "NodeNext",
    "moduleResolution": "NodeNext",
    "strict": true,
    "outDir": "./dist",
    "rootDir": "./src"
  },
  "include": ["src"]
}
```

Module resolution must match the actual runtime and build environment. TypeScript's documentation distinguishes Node-aware resolution modes from bundler resolution, particularly in how package exports and relative import extensions are handled.


# **8.5. TypeScript's type system**

TypeScript uses a structural type system.

This means compatibility is primarily based on the structure of a value rather than requiring it to explicitly declare that it implements a particular named type.

### **8.5.1. Static typing**

```js
let age: number = 25;

age = 30;

// Compile-time error:
age = "thirty";
```

TypeScript prevents the invalid assignment during type checking.

### **8.5.2. Type inference**

You do not have to annotate every variable.

```js
let merchantName = "Example Store";

let transactionCount = 100;

let isActive = true;
```

TypeScript infers:

```js
merchantName: string
transactionCount: number
isActive: boolean
```

Prefer inference where the intended type is clear.

### **8.5.3. Type annotations**

A type annotation follows the variable or parameter name:

```js
let amount: number = 2500;

function findMerchant(id: number): string {
    return `Merchant ${id}`;
}
```

### **8.5.4. Type aliases**

A type alias defines a name for a type.

```js
type MerchantId = string;

type Currency = "NPR" | "USD" | "EUR";

type TransactionStatus =
    "PENDING" |
    "APPROVED" |
    "DECLINED";
```

Use aliases to represent meaningful domain concepts.

### **8.5.5. Interfaces**

Interfaces describe object structures.

```js
interface Merchant {
    id: string;
    name: string;
    status: string;
    currency: string;
}
```

An object can conform structurally:

```js
const merchant: Merchant = {
    id: "M1001",
    name: "Example Store",
    status: "ACTIVE",
    currency: "NPR"
};
```

### **8.5.6. Interface versus type alias**

| Capability              | Interface                         | Type alias   |
| ----------------------- | --------------------------------- | ------------ |
| Object structure        | Yes                               | Yes          |
| Extending object shapes | `extends`                         | Intersection |
| Union types             | No direct declaration form        | Yes          |
| Primitive aliases       | No                                | Yes          |
| Tuple aliases           | No direct declaration form        | Yes          |
| Declaration merging     | Yes                               | No           |
| Mapped types            | Not directly as an interface body | Yes          |
| General type expression | Limited to object shape           | Broad        |

Use either where appropriate.

A practical guideline:

- Prefer interfaces for public object contracts that may be extended.
- Prefer aliases for unions, intersections, tuples, function types, and calculated types.

### **8.5.7. Structural typing**

```js
interface Point {
    x: number;
    y: number;
}

function printPoint(point: Point): void {
    console.log(point.x, point.y);
}

const location = {
    x: 10,
    y: 20,
    name: "Kathmandu"
};

printPoint(location);
```

This works because `location` contains all the required properties of `Point`.

It does not need to explicitly declare `implements Point`.

# **8.6. Primitive types**

### **8.6.1. String**

```js
let merchantName: string = "Example Store";
```

Template literals:

```js
const message = `Merchant: ${merchantName}`;
```

### **8.6.2. Number**

```js
let amount: number = 2500;
let taxRate: number = 0.13;
let transactionCount: number = 100;
```

JavaScript numbers use IEEE 754 double-precision floating-point representation.

This matters for finance.

For example:

```js
console.log(0.1 + 0.2);
// 0.30000000000000004
```

Do not use ordinary floating-point arithmetic as the authoritative representation for monetary calculations.

A better basic approach is to use integer minor units where the currency's scale is known:

```js
type Money = {
    currency: "NPR" | "USD";
    minorUnits: bigint;
};

const payment: Money = {
    currency: "NPR",
    minorUnits: 250000n
};
```

Here the interpretation of minor units must be defined by the application's currency rules.

Alternatively, use a well-tested decimal arithmetic library when calculations require precise decimal operations.

### **8.6.3. Boolean**

```js
let isAuthenticated: boolean = true;
```

### **8.6.4. BigInt**

```js
const largeIdentifier = 9007199254740993n;
```

BigInt supports integer values beyond the safe integer range of JavaScript's `number`.

Important limitations:

- BigInt cannot be freely mixed with `number` arithmetic.
- Standard `JSON.stringify()` does not serialize BigInt directly.
- BigInt is not a replacement for decimal monetary arithmetic.

### **8.6.5. Symbol**

```js
const internalId = Symbol("internal-id");
```

Symbols provide unique primitive values and can be used as object property keys.

### **8.6.6. Null and undefined**

```js
let result: string | null = null;

let optionalValue: string | undefined = undefined;
```

With strict null checking, `null` and `undefined` are handled explicitly.

### **8.6.7. Void**

`void` commonly represents a function that does not return a meaningful value.

```js
function logMessage(message: string): void {
    console.log(message);
}
```

### **8.6.8. Never**

`never` represents values that cannot occur.

```js
function throwError(message: string): never {
    throw new Error(message);
}
```

It is also valuable for exhaustive control-flow checking.

### **8.6.9. Any**

`any` disables most meaningful type checking for that value.

```js
let data: any = "hello";

data = 100;

data.nonExistingMethod();
```

The compiler allows these operations even though they may fail at runtime.

Avoid spreading `any` throughout a codebase.

### **8.6.10. Unknown**

`unknown` is the safer alternative for values whose type is not known.

```js
let data: unknown = JSON.parse('{"status":"ACTIVE"}');
```

You cannot safely access its properties until you narrow or validate it.

```js
if (
    typeof data === "object" &&
    data !== null
) {
    console.log("Received an object");
}
```

### **8.6.11. Object**

`object` represents non-primitive values.

It is not the same as the general-purpose `Object` interface, and it does not describe an arbitrary object with known properties.

Prefer an explicit object type:

```js
type MerchantSummary = {
    id: string;
    name: string;
};
```

### **8.6.12. Fundamental type reference**

| Type        | Meaning                                 |
| ----------- | --------------------------------------- |
| `string`    | Text                                    |
| `number`    | Numeric value                           |
| `boolean`   | True or false                           |
| `bigint`    | Arbitrary-precision integer             |
| `symbol`    | Unique symbol primitive                 |
| `null`      | Explicit absence                        |
| `undefined` | Missing or uninitialized value          |
| `void`      | No meaningful function result           |
| `never`     | Impossible value                        |
| `unknown`   | Value requiring validation or narrowing |
| `any`       | Escapes type checking                   |
| `object`    | Non-primitive object                    |

# **8.7. Arrays and tuples**

### **8.7.1. Arrays**

```js
const merchantIds: string[] = [
    "M1001",
    "M1002",
    "M1003"
];
```

Alternative syntax:

```js
const amounts: Array<number> = [
    100,
    250,
    500
];
```

Both forms express arrays of a particular type.

### **8.7.2. Readonly arrays**

```js
const statuses: readonly string[] = [
    "PENDING",
    "APPROVED"
];
```

Or:

```js
const statuses: ReadonlyArray<string> = [
    "PENDING",
    "APPROVED"
];
```

The array cannot be modified through that readonly reference.

### **8.7.3. Tuples**

A tuple represents an array with specific element positions and types.

```js
type Coordinates = [number, number];

const location: Coordinates = [
    27.7172,
    85.3240
];
```

Named tuple elements:

```js
type TransactionSummary = [
    transactionId: string,
    amount: number,
    approved: boolean
];
```

### **8.7.4. Optional tuple elements**

```js
type ApiResult = [
    statusCode: number,
    message?: string
];
```

### **8.7.5. Rest elements in tuples**

```js
type RequestArguments = [
    method: string,
    endpoint: string,
    ...headers: string[]
];
```

Tuples are especially useful for representing fixed argument sequences and structured return values.

# **8.8. Unions, intersections, and literal types**

These are essential TypeScript concepts for expressive application models.

### **8.8.1. Union types**

A union represents a value that can be one of several types.

```js
let merchantId: string | number;

merchantId = "M1001";
merchantId = 1001;
```

The value must be compatible with at least one member of the union.

### **8.8.2. Literal types**

```js
type PaymentStatus =
    "PENDING" |
    "APPROVED" |
    "DECLINED";
```

This is more precise than:

```js
type PaymentStatus = string;
```

It prevents accidental values such as `"SUCESS"` or `"APPROVE"`.

### **8.8.3. Intersection types**

An intersection combines requirements from several types.

```js
type Identifiable = {
    id: string;
};

type Timestamped = {
    createdAt: string;
};

type MerchantRecord =
    Identifiable & Timestamped & {
        name: string;
    };
```

Equivalent object structure:

```js
const merchant: MerchantRecord = {
    id: "M1001",
    createdAt: "2026-11-26T10:00:00+05:45",
    name: "Example Store"
};
```

### **8.8.4. Union versus intersection**

| Expression | Interpretation                  |
| ---------- | ------------------------------- |
| `A \\| B`  | A value compatible with A or B  |
| `A & B`    | A value satisfying both A and B |

### **8.8.5. Literal inference**

```js
const status = "APPROVED";
```

TypeScript generally infers the literal type `"APPROVED"` for this `const`.

By contrast:

```js
let status = "APPROVED";
```

The type is generally inferred as `string`, because the variable can be reassigned to another string.

### **8.8.6.**`as const`

```js
const transactionStatuses = [
    "PENDING",
    "APPROVED",
    "DECLINED"
] as const;
```

TypeScript infers a readonly tuple with literal members.

You can derive a union:

```js
type TransactionStatus =
    typeof transactionStatuses[number];
```

This produces:

```js
type TransactionStatus =
    "PENDING" |
    "APPROVED" |
    "DECLINED";
```

This technique is useful for keeping runtime constants and static types in sync.

# **8.9. Type narrowing and type guards**

A union type may describe several possible values. Type narrowing allows TypeScript to identify which type applies within a particular branch.

### **8.9.1.**`typeof`

```js
function printId(id: string | number): void {
    if (typeof id === "string") {
        console.log(id.toUpperCase());
    } else {
        console.log(id.toFixed(0));
    }
}
```

Within each branch, the type is narrowed.

### **8.9.2.**`instanceof`

```js
function formatDate(value: Date | string): string {
    if (value instanceof Date) {
        return value.toISOString();
    }

    return value;
}
```

### **8.9.3.**`in`**operator**

```js
type CardPayment = {
    cardLastFour: string;
};

type BankTransfer = {
    accountReference: string;
};

function describePayment(
    payment: CardPayment | BankTransfer
): string {
    if ("cardLastFour" in payment) {
        return `Card ending ${payment.cardLastFour}`;
    }

    return `Bank reference ${payment.accountReference}`;
}
```

### **8.9.4. Truthiness narrowing**

```js
function getDisplayName(
    name: string | null | undefined
): string {
    if (name) {
        return name;
    }

    return "Unknown";
}
```

Be careful: truthiness checks also reject valid falsy values such as `0` and `""`.

Where those values are valid, use explicit null/undefined checks.

### **8.9.5. User-defined type guards**

A user-defined guard uses a type predicate.

```js
type Merchant = {
    id: string;
    name: string;
};

function isMerchant(value: unknown): value is Merchant {
    if (
        typeof value !== "object" ||
        value === null
    ) {
        return false;
    }

    const record = value as Record<string, unknown>;

    return (
        typeof record.id === "string" &&
        typeof record.name === "string"
    );
}
```

Usage:

```js
const value: unknown = {
    id: "M1001",
    name: "Example Store"
};

if (isMerchant(value)) {
    console.log(value.name);
}
```

The type guard provides a reusable validation condition.

However, a type predicate is only as trustworthy as its implementation. Writing `value is Merchant` does not magically validate the object.

### **8.9.6. Assertion functions**

An assertion function can tell TypeScript that a condition must hold after the function returns successfully.

```js
function assertString(
    value: unknown
): asserts value is string {
    if (typeof value !== "string") {
        throw new TypeError("Expected string");
    }
}
```

Usage:

```js
const input: unknown = "TXN-100001";

assertString(input);

console.log(input.toUpperCase());
```

### **8.9.7. Discriminated unions**

A discriminated union is one of the most useful patterns for representing states and messages.

```js
type PaymentEvent =
    | {
        type: "PAYMENT_APPROVED";
        transactionId: string;
        amount: number;
    }
    | {
        type: "PAYMENT_DECLINED";
        transactionId: string;
        reason: string;
    }
    | {
        type: "PAYMENT_PENDING";
        transactionId: string;
    };
```

Process the event:

```js
function handlePaymentEvent(
    event: PaymentEvent
): void {
    switch (event.type) {
        case "PAYMENT_APPROVED":
            console.log(event.amount);
            break;

        case "PAYMENT_DECLINED":
            console.log(event.reason);
            break;

        case "PAYMENT_PENDING":
            console.log("Awaiting result");
            break;
    }
}
```

TypeScript understands which fields are available in each case.

### **8.9.8. Exhaustiveness checking with**`never`

```js
function assertNever(value: never): never {
    throw new Error(`Unhandled case: ${value}`);
}

function handleEvent(event: PaymentEvent): string {
    switch (event.type) {
        case "PAYMENT_APPROVED":
            return "Approved";

        case "PAYMENT_DECLINED":
            return "Declined";

        case "PAYMENT_PENDING":
            return "Pending";

        default:
            return assertNever(event);
    }
}
```

When a new event type is added, the compiler can reveal unhandled cases.

This is especially useful for:

- Payment status handling.
- API response types.
- Workflow state machines.
- Event processing.
- User-interface state.
- Device notification messages.

The TypeScript Handbook specifically recommends discriminated unions and exhaustive narrowing for modeling different message variants.


# **8.10. Object types and property modifiers**

Objects are central to TypeScript applications. Interfaces and type aliases allow you to describe the shape of objects and the relationships between their properties.

### **8.10.1. Basic object types**

```js
type Merchant = {
    id: string;
    name: string;
    currency: string;
    active: boolean;
};
```

A compatible object:

```js
const merchant: Merchant = {
    id: "M1001",
    name: "Example Store",
    currency: "NPR",
    active: true
};
```

### **8.10.2. Optional properties**

Use `?` when a property may be absent.

```js
interface Merchant {
    id: string;
    name: string;
    email?: string;
    phone?: string;
}
```

A valid object:

```js
const merchant: Merchant = {
    id: "M1001",
    name: "Example Store"
};
```

An optional property is not necessarily equivalent to a required property whose value can be `undefined`.

### **8.10.3. Readonly properties**

```js
interface Transaction {
    readonly id: string;
    readonly createdAt: string;
    status: "PENDING" | "APPROVED" | "DECLINED";
}
```

You can update `status`:

```js
transaction.status = "APPROVED";
```

But you cannot reassign `id` through this type.

`readonly` is a compile-time restriction. It does not automatically freeze an object at runtime.


### **8.10.4. Readonly versus runtime immutability**

TypeScript:

```js
const merchant = {
    readonlyName: "Example Store"
} as const;
```

At compile time, the object's properties are treated as readonly.

For runtime freezing:

```js
const configuration = Object.freeze({
    apiVersion: "v1",
    timeout: 5000
});
```

`Object.freeze()` is shallow. Nested objects remain independently mutable unless they are also frozen.

### **8.10.5. Index signatures**

Index signatures describe objects with keys of a particular type.

```js
interface MerchantMetadata {
    [key: string]: string;
}

const metadata: MerchantMetadata = {
    region: "Kathmandu",
    category: "RETAIL",
    currency: "NPR"
};
```

A more flexible dictionary:

```js
type MetadataValue =
    string | number | boolean;

interface Metadata {
    [key: string]: MetadataValue;
}
```

Use index signatures deliberately. If an object has a known set of fields, explicitly declare them rather than making every property arbitrary.

### **8.10.6. Record**

The built-in `Record` utility constructs an object type with a specific key and value type.

```js
type CurrencyLabels = Record<
    "NPR" | "USD" | "EUR",
    string
>;

const labels: CurrencyLabels = {
    NPR: "Nepalese Rupee",
    USD: "US Dollar",
    EUR: "Euro"
};
```

### **8.10.7. Excess property checking**

TypeScript performs additional checks for object literals assigned directly to object types.

```js
interface Merchant {
    id: string;
    name: string;
}

const merchant: Merchant = {
    id: "M1001",
    name: "Example Store",
    password: "secret"
};
```

This direct object literal produces an error because `password` is not part of `Merchant`.

This helps detect unexpected fields, but it is not a runtime restriction and does not mean TypeScript objects are always exact or sealed.

### **8.10.8. Optional versus nullable fields**

These declarations express different ideas:

```js
type A = {
    email?: string;
};
```

The `email` property may be absent.

```js
type B = {
    email: string | null;
};
```

The property must exist, but it may contain `null`.

```js
type C = {
    email?: string | null;
};
```

The property may be absent, or present with a string or `null`.

Model API contracts according to the actual server behavior.

# **8.11. Functions**

TypeScript supports normal JavaScript functions and adds type annotations, overloaded signatures, generic parameters, and contextual typing.

### **8.11.1. Function declaration**

```js
function add(
    a: number,
    b: number
): number {
    return a + b;
}
```

### **8.11.2. Function expressions**

```js
const subtract = function (
    a: number,
    b: number
): number {
    return a - b;
};
```

### **8.11.3. Arrow functions**

```js
const multiply = (
    a: number,
    b: number
): number => {
    return a * b;
};
```

For concise functions:

```js
const square = (n: number): number => n * n;
```

### **8.11.4. Optional parameters**

```js
function greet(
    name: string,
    title?: string
): string {
    return title
        ? `Hello, ${title} ${name}`
        : `Hello, ${name}`;
}
```

Optional parameters must generally follow required parameters.

### **8.11.5. Default parameters**

```js
function createSession(
    timeoutSeconds: number = 1800
): number {
    return timeoutSeconds;
}

createSession();
createSession(600);
```

### **8.11.6. Rest parameters**

```js
function sum(...values: number[]): number {
    return values.reduce(
        (total, value) => total + value,
        0
    );
}

console.log(sum(10, 20, 30));
```

### **8.11.7. Function types**

You can describe a function independently of its implementation.

```js
type TransactionValidator = (
    transactionId: string,
    amount: number
) => boolean;
```

Implement it:

```js
const validateTransaction: TransactionValidator =
    (transactionId, amount) => {
        return (
            transactionId.length > 0 &&
            amount > 0
        );
    };
```

### **8.11.8. Callback functions**

```js
type Transaction = {
    id: string;
    amount: number;
};

function processTransactions(
    transactions: Transaction[],
    callback: (transaction: Transaction) => void
): void {
    for (const transaction of transactions) {
        callback(transaction);
    }
}
```

Usage:

```js
processTransactions(
    [
        { id: "TXN-001", amount: 1000 },
        { id: "TXN-002", amount: 2500 }
    ],
    (transaction) => {
        console.log(transaction.id);
    }
);
```

TypeScript infers the callback parameter from the function signature.

### **8.11.9. Function overloads**

Overloads allow one function name to support several call signatures.

```js
function formatId(value: string): string;
function formatId(value: number): string;

function formatId(value: string | number): string {
    return String(value).toUpperCase();
}
```

Usage:

```js
formatId("txn-001");
formatId(1001);
```

Use overloads when different input forms require distinct call signatures or return types.

Avoid unnecessary overloads when a single union type expresses the same operation more simply.


### **8.11.10. Generic functions**

A generic function uses a type parameter.

```js
function identity<T>(value: T): T {
    return value;
}

const name = identity("Merchant");
const count = identity(100);
```

The function preserves the input type rather than losing it to a broad type such as `unknown` or `any`.

### **8.11.11.**`this`**parameters**

JavaScript's `this` behavior can be context-dependent.

TypeScript can describe the expected `this` context:

```js
interface Session {
    id: string;
    close(): void;
}

function closeSession(
    this: Session
): void {
    console.log(`Closing ${this.id}`);
}
```

The special `this` parameter is a TypeScript-only annotation and is removed during compilation.

This is useful when designing callbacks or methods whose invocation context matters.


# **8.12. Generics**

Generics are among the most powerful parts of TypeScript.

They allow functions, classes, interfaces, and type aliases to operate across multiple types while preserving meaningful type information.

### **8.12.1. Why generics?**

Without generics:

```js
function getFirstString(
    values: string[]
): string | undefined {
    return values[0];
}

function getFirstNumber(
    values: number[]
): number | undefined {
    return values[0];
}
```

This duplicates logic.

A generic implementation:

```js
function getFirst<T>(
    values: T[]
): T | undefined {
    return values[0];
}
```

Usage:

```js
const firstName = getFirst([
    "Alice",
    "Bob"
]);

const firstNumber = getFirst([
    10,
    20,
    30
]);
```

TypeScript infers each return type.

### **8.12.2. Multiple generic parameters**

```js
function createPair<T, U>(
    first: T,
    second: U
): [T, U] {
    return [first, second];
}

const pair = createPair(
    "Merchant",
    1001
);
```

The inferred tuple type is:

```js
[string, number]
```

### **8.12.3. Generic interfaces**

```js
interface ApiResponse<T> {
    success: boolean;
    data: T;
    message?: string;
}
```

Use with different models:

```js
type Merchant = {
    id: string;
    name: string;
};

type Transaction = {
    id: string;
    amount: number;
};
```

```js
const merchantResponse: ApiResponse<Merchant> = {
    success: true,
    data: {
        id: "M1001",
        name: "Example Store"
    }
};
```

```js
const transactionResponse: ApiResponse<Transaction> = {
    success: true,
    data: {
        id: "TXN-001",
        amount: 2500
    }
};
```

### **8.12.4. Generic constraints**

A constraint limits what types can be used as a generic argument.

```js
function getLength<T extends { length: number }>(
    value: T
): number {
    return value.length;
}
```

Valid usage:

```js
getLength("Merchant");
getLength([1, 2, 3]);
```

An ordinary object without `length` does not satisfy the constraint.

### **8.12.5.**`keyof`

`keyof` produces a union of an object's keys.

```js
interface Merchant {
    id: string;
    name: string;
    status: string;
}

type MerchantKey = keyof Merchant;
```

Equivalent:

```js
type MerchantKey =
    "id" | "name" | "status";
```

### **8.12.6. Generic property accessor**

Combine `keyof` with a generic constraint:

```js
function getProperty<
    T extends object,
    K extends keyof T
>(
    object: T,
    key: K
): T[K] {
    return object[key];
}
```

Usage:

```js
const merchant = {
    id: "M1001",
    name: "Example Store",
    active: true
};

const name = getProperty(merchant, "name");
const active = getProperty(merchant, "active");
```

The return type corresponds to the selected property.

TypeScript's generics documentation uses this type of constrained-key pattern to prevent access to properties that do not exist.

### **8.12.7. Generic defaults**

```js
interface ApiResult<T = unknown> {
    data: T;
    timestamp: string;
}
```

When the type parameter is not supplied or inferred, `unknown` becomes the default.

### **8.12.8. Generic classes**

```js
class Repository<T> {
    private items: T[] = [];

    add(item: T): void {
        this.items.push(item);
    }

    findAll(): readonly T[] {
        return this.items;
    }

    clear(): void {
        this.items = [];
    }
}
```

Usage:

```js
type Merchant = {
    id: string;
    name: string;
};

const repository = new Repository<Merchant>();

repository.add({
    id: "M1001",
    name: "Example Store"
});
```

### **8.12.9. Generic constraints on constructors**

When a generic needs to instantiate a class, the constructor type must be represented.

```js
type Constructor<T> = new (...args: unknown[]) => T;

function createInstance<T>(
    type: Constructor<T>
): T {
    return new type();
}
```

This example is suitable for classes with compatible zero-argument constructors. Constructor argument types can be modeled more precisely when needed.

### **8.12.10. When generics are useful**

Use generics for:

- Repositories.
- API response wrappers.
- Collections.
- Reusable validators.
- Pagination models.
- Event handlers.
- State containers.
- Utility functions.
- Shared libraries.

Do not make a function generic merely to make it look advanced. A generic should preserve or express meaningful relationships between types.

# **8.13. Advanced type manipulation**

TypeScript can calculate new types from existing types.

This capability enables reusable API contracts, sophisticated validation interfaces, and generic frameworks.

### **8.13.1.**`typeof`**in type position**

JavaScript's `typeof` is a runtime operator, but TypeScript also uses it in type expressions.

```js
const paymentConfig = {
    currency: "NPR",
    timeout: 30000,
    retryEnabled: true
};

type PaymentConfig = typeof paymentConfig;
```

The result describes the inferred object type.

### **8.13.2.**`keyof`

```js
type Config = {
    host: string;
    port: number;
    enabled: boolean;
};

type ConfigKeys = keyof Config;
```

The resulting type is:

```js
"host" | "port" | "enabled"
```

### **8.13.3. Indexed access types**

```js
type Merchant = {
    id: string;
    name: string;
    active: boolean;
};

type MerchantName = Merchant["name"];
```

The resulting type is `string`.

Multiple properties:

```js
type MerchantSummary =
    Merchant["id" | "name"];
```

### **8.13.4. Conditional types**

Conditional types express type-level conditions.

```js
type IsString<T> =
    T extends string ? true : false;

type A = IsString<string>;
type B = IsString<number>;
```

Conceptually:

```js
type A = true;
type B = false;
```

### **8.13.5. Conditional type inference with**`infer`

```js
type ElementType<T> =
    T extends readonly (infer U)[]
        ? U
        : never;
```

Usage:

```js
type Names = string[];
type Name = ElementType<Names>;
```

`Name` becomes `string`.

### **8.13.6. Mapped types**

Mapped types transform property definitions.

```js
type ReadonlyType<T> = {
    readonly [K in keyof T]: T[K];
};
```

Make properties optional:

```js
type OptionalType<T> = {
    [K in keyof T]?: T[K];
};
```

Make properties mutable:

```js
type MutableType<T> = {
    -readonly [K in keyof T]: T[K];
};
```

Remove optionality:

```js
type RequiredType<T> = {
    [K in keyof T]-?: T[K];
};
```

### **8.13.7. Key remapping**

Mapped types can also rename or filter keys using `as`.

```js
type Getters<T> = {
    [K in keyof T as `get${Capitalize<string & K>}`]:
        () => T[K];
};
```

For:

```js
type Merchant = {
    id: string;
    name: string;
};
```

The generated type has keys conceptually equivalent to:

```js
type MerchantGetters = {
    getId: () => string;
    getName: () => string;
};
```

### **8.13.8. Template literal types**

Template literal types create new string types from existing literal types.

```js
type PaymentEventName =
    `payment.${"approved" | "declined" | "pending"}`;
```

The resulting union:

```js
type PaymentEventName =
    | "payment.approved"
    | "payment.declined"
    | "payment.pending";
```

This can be useful for event naming conventions and typed application events.

### **8.13.9. Branded types**

Sometimes two values have the same underlying primitive type but should not be interchangeable.

For example, a merchant ID and transaction ID may both be strings.

```js
type Brand<T, Name extends string> =
    T & { readonly __brand: Name };

type MerchantId = Brand<string, "MerchantId">;
type TransactionId = Brand<string, "TransactionId">;
```

Conversion functions:

```js
function merchantId(value: string): MerchantId {
    return value as MerchantId;
}

function transactionId(value: string): TransactionId {
    return value as TransactionId;
}
```

Now functions can distinguish them:

```js
function loadMerchant(id: MerchantId): void {
    console.log(id);
}

const merchant = merchantId("M1001");
const transaction = transactionId("TXN-001");

loadMerchant(merchant);

// Compile-time error:
loadMerchant(transaction);
```

A branded type improves static separation, but its constructor or validation boundary still needs to enforce the underlying value's format.

### **8.13.10. Distributive conditional types**

Conditional types can distribute over union types when the checked type is a naked type parameter.

```js
type ToArray<T> =
    T extends unknown ? T[] : never;

type Result = ToArray<string | number>;
```

Result:

```js
string[] | number[]
```

This differs from an array whose elements can be either string or number:

```js
type Result = (string | number)[];
```

The distinction matters in advanced generic APIs.

### **8.13.11. When advanced type manipulation is appropriate**

Use advanced types when they:

- Reduce repeated definitions.
- Model real domain relationships.
- Improve API contracts.
- Make invalid combinations harder to express.
- Preserve useful information through generic abstractions.

Avoid excessive conditional and recursive types that make the application difficult to understand or dramatically slow down type checking.

Official reference: [TypeScript — Creating Types from Types](https://www.typescriptlang.org/docs/handbook/2/types-from-types.html)


# **8.14. Utility types**

TypeScript provides built-in utility types that transform existing types.

These are used extensively in production code.

### **8.14.1. Partial**

Makes every property optional.

```
interface Merchant {
    id: string;
    name: string;
    email: string;
}

type MerchantUpdate = Partial<Merchant>;
```

Useful for update operations, although an API should still define which fields are actually editable.

### **8.14.2. Required**

Makes all properties required.

```
type CompleteMerchant =
    Required<Merchant>;
```

### **8.14.3. Readonly**

Makes properties readonly.

```
type ImmutableMerchant =
    Readonly<Merchant>;
```

### **8.14.4. Pick**

Selects particular properties.

```
type MerchantSummary =
    Pick<Merchant, "id" | "name">;
```

### **8.14.5. Omit**

Excludes selected properties.

```
type MerchantPublic =
    Omit<Merchant, "email">;
```

Do not use `Omit` as the only mechanism for controlling sensitive fields. Runtime serialization and API response construction must also be deliberate.

### **8.14.6. Record**

Creates a type from a key and value type.

```
type StatusCounts = Record<
    "PENDING" | "APPROVED" | "DECLINED",
    number
>;
```

### **8.14.7. Exclude**

Removes union members.

```
type AllStatuses =
    "PENDING" | "APPROVED" | "DECLINED";

type FinalStatuses =
    Exclude<AllStatuses, "PENDING">;
```

### **8.14.8. Extract**

Keeps selected union members.

```
type ApprovedOrDeclined =
    Extract<AllStatuses, "APPROVED" | "DECLINED">;
```

### **8.14.9. NonNullable**

Removes `null` and `undefined`.

```
type MaybeString =
    string | null | undefined;

type StringValue =
    NonNullable<MaybeString>;
```

### **8.14.10. Parameters**

Extracts function parameter types as a tuple.

```
function createMerchant(
    name: string,
    currency: string,
    active: boolean
): void {}

type CreateMerchantArgs =
    Parameters<typeof createMerchant>;
```

### **8.14.11. ReturnType**

Extracts a function's return type.

```
function getMerchant() {
    return {
        id: "M1001",
        name: "Example Store"
    };
}

type Merchant =
    ReturnType<typeof getMerchant>;
```

### **8.14.12. Awaited**

Unwraps the type of a promise-like result.

```
type Response = Promise<
    Promise<{
        success: boolean;
    }>
>;

type ResolvedResponse = Awaited<Response>;
```

The result is:

```
{
    success: boolean;
}
```

### **8.14.13. ConstructorParameters and InstanceType**

```
class MerchantService {
    constructor(
        public endpoint: string,
        public timeout: number
    ) {}
}
```

Constructor parameter types:

```
type MerchantServiceArgs =
    ConstructorParameters<typeof MerchantService>;
```

Instance type:

```
type MerchantServiceInstance =
    InstanceType<typeof MerchantService>;
```

### **8.14.14. Utility type reference table**

| Utility                    | Purpose                       |
| -------------------------- | ----------------------------- |
| `Partial<T>`               | Make properties optional      |
| `Required<T>`              | Make properties required      |
| `Readonly<T>`              | Make properties readonly      |
| `Pick<T, K>`               | Select properties             |
| `Omit<T, K>`               | Exclude properties            |
| `Record<K, V>`             | Create key-value object type  |
| `Exclude<T, U>`            | Remove union members          |
| `Extract<T, U>`            | Retain union members          |
| `NonNullable<T>`           | Remove null and undefined     |
| `Parameters<F>`            | Get function argument types   |
| `ReturnType<F>`            | Get function result type      |
| `Awaited<T>`               | Resolve promise-like types    |
| `InstanceType<C>`          | Get constructed instance type |
| `ConstructorParameters<C>` | Get constructor parameters    |

These utility types are part of the standard TypeScript type library.

[image](https://www.google.com/s2/favicons?domain=https://www.typescriptlang.org\&sz=32)

Utility Types+1



# **8.15. Enums and constant objects**

TypeScript supports enumerations, but union types and constant objects are often preferable in modern application code.

### **8.15.1. Numeric enums**

```
enum TransactionStatus {
    Pending,
    Approved,
    Declined
}
```

Numeric values are assigned starting from zero unless explicit values are provided.

### **8.15.2. String enums**

```
enum TransactionStatus {
    Pending = "PENDING",
    Approved = "APPROVED",
    Declined = "DECLINED"
}
```

String enums are more readable when values are exchanged with APIs.

### **8.15.3. Constant object alternative**

```
const TransactionStatus = {
    Pending: "PENDING",
    Approved: "APPROVED",
    Declined: "DECLINED"
} as const;

type TransactionStatus =
    typeof TransactionStatus[keyof typeof TransactionStatus];
```

Benefits include:

- Direct JavaScript object values.
- Literal union type derivation.
- Explicit control over values.
- Straightforward JSON serialization.

### **8.15.4. When to use enums**

Use enums when:

- A codebase already follows an enum-based convention.
- A named runtime enumeration is useful.
- The framework or API is designed around enums.
- The emitted runtime representation is acceptable.

Prefer a constant object plus a literal union for many simple API status models.

Avoid `const enum` in public libraries and codebases with complicated build pipelines unless the compiler and transformer behavior is fully understood.

# **8.16. Classes and object-oriented programming**

TypeScript supports JavaScript classes with additional type-system features.

Classes are useful for encapsulating state and behavior, although many application models are more easily represented by plain objects and functions.

### **8.16.1. Basic class**

```
class Merchant {
    id: string;
    name: string;

    constructor(id: string, name: string) {
        this.id = id;
        this.name = name;
    }

    describe(): string {
        return `${this.id}: ${this.name}`;
    }
}

const merchant = new Merchant("M1001", "Example Store");

console.log(merchant.describe());
```

### **8.16.2. Parameter properties**

TypeScript can declare and initialize class members through constructor parameters:

```
class Merchant {
    constructor(
        public readonly id: string,
        public name: string
    ) {}

    describe(): string {
        return `${this.id}: ${this.name}`;
    }
}
```

This is concise but is TypeScript-specific syntax that is transformed during compilation.

### **8.16.3. Access modifiers**

| Modifier    | Meaning                                                                            |
| ----------- | ---------------------------------------------------------------------------------- |
| `public`    | Accessible from outside and subclasses                                             |
| `private`   | Accessible only within the declaring class, according to TypeScript's access rules |
| `protected` | Accessible in the declaring class and derived classes                              |
| `readonly`  | Cannot be reassigned after initialization, subject to class rules                  |

Example:

```
class Account {
    public readonly accountId: string;

    private balance: number;

    protected status: string;

    constructor(accountId: string, balance: number) {
        this.accountId = accountId;
        this.balance = balance;
        this.status = "ACTIVE";
    }

    getBalance(): number {
        return this.balance;
    }
}
```

TypeScript's `private` is primarily a compile-time restriction. JavaScript's native `#privateField` syntax provides runtime private-field semantics.

### **8.16.4. Native private fields**

```
class Account {
    #balance: number;

    constructor(balance: number) {
        this.#balance = balance;
    }

    getBalance(): number {
        return this.#balance;
    }
}
```

The `#balance` field is enforced by JavaScript at runtime.

### **8.16.5. Inheritance**

```
class PaymentMethod {
    constructor(
        public readonly id: string
    ) {}

    describe(): string {
        return `Payment method ${this.id}`;
    }
}
```

Derived class:

```
class CardPaymentMethod extends PaymentMethod {
    constructor(
        id: string,
        public lastFour: string
    ) {
        super(id);
    }

    override describe(): string {
        return `Card ending ${this.lastFour}`;
    }
}
```

The `override` keyword makes the intention explicit.

### **8.16.6. Abstract classes**

```
abstract class PaymentProcessor {
    abstract process(amount: number): Promise<void>;

    validateAmount(amount: number): boolean {
        return amount > 0;
    }
}
```

An abstract class cannot be instantiated directly. It provides shared structure for concrete implementations.

### **8.16.7. Interfaces and classes**

```
interface PaymentGateway {
    authorize(amount: number): Promise<boolean>;
}

class BankGateway implements PaymentGateway {
    async authorize(amount: number): Promise<boolean> {
        return amount > 0;
    }
}
```

The class must satisfy the interface's required structure.

### **8.16.8. Static members**

```
class Application {
    static readonly VERSION = "1.0.0";

    static getVersion(): string {
        return Application.VERSION;
    }
}
```

Static members belong to the class rather than an individual instance.

### **8.16.9. Getters and setters**

```
class MerchantProfile {
    private _name: string;

    constructor(name: string) {
        this._name = name;
    }

    get name(): string {
        return this._name;
    }

    set name(value: string) {
        if (value.trim().length === 0) {
            throw new Error("Name is required");
        }

        this._name = value;
    }
}
```

Use getters and setters when they provide a clear abstraction or enforce an invariant. Do not introduce them automatically for every property.

### **8.16.10. Composition over inheritance**

Instead of building deep inheritance hierarchies, prefer composing capabilities.

```
interface Logger {
    log(message: string): void;
}

interface Clock {
    now(): Date;
}

class TransactionService {
    constructor(
        private readonly logger: Logger,
        private readonly clock: Clock
    ) {}

    process(): void {
        this.logger.log(
            `Processing at ${this.clock.now().toISOString()}`
        );
    }
}
```

This is easier to test and replace than a hierarchy of tightly coupled service classes.

TypeScript's class documentation covers inheritance, access modifiers, abstract classes, and related class behavior.

[image](https://www.google.com/s2/favicons?domain=https://www.typescriptlang.org\&sz=32)

Classes+1



# **8.17. Interfaces, contracts, and software design**

TypeScript's type system is especially valuable when modeling boundaries between modules and services.

### **8.17.1. Programming to interfaces**

```
interface MerchantRepository {
    findById(id: string): Promise<Merchant | null>;

    save(merchant: Merchant): Promise<void>;
}
```

A service depends on the contract:

```
class MerchantService {
    constructor(
        private readonly repository: MerchantRepository
    ) {}

    async getMerchant(id: string): Promise<Merchant> {
        const merchant =
            await this.repository.findById(id);

        if (!merchant) {
            throw new Error("Merchant not found");
        }

        return merchant;
    }
}
```

An implementation can use PostgreSQL, a remote API, or a mock.

### **8.17.2. Dependency inversion**

High-level application logic should depend on abstractions rather than directly depending on infrastructure details.

```
Merchant API handler
        |
        v
Merchant service
        |
        v
Merchant repository interface
        |
        +---- PostgreSQL implementation
        |
        +---- Test implementation
```

This makes changes easier and improves testability.

### **8.17.3. Discriminated unions for application state**

```
type LoadingState<T> =
    | { status: "idle" }
    | { status: "loading" }
    | { status: "success"; data: T }
    | { status: "error"; message: string };
```

A component can render each state explicitly:

```
function describeState<T>(
    state: LoadingState<T>
): string {
    switch (state.status) {
        case "idle":
            return "Not started";

        case "loading":
            return "Loading";

        case "success":
            return "Loaded successfully";

        case "error":
            return state.message;
    }
}
```

This prevents contradictory combinations such as:

```
{
    isLoading: true,
    isSuccess: true,
    isError: true
}
```

A discriminated union makes the permitted states explicit.

# **8.18. Modules and project organization**

TypeScript supports JavaScript's module systems, with ECMAScript modules (ESM) as the modern standard.

### **8.18.1. Named exports**

`merchant.ts`:

```
export interface Merchant {
    id: string;
    name: string;
}

export function getMerchantLabel(
    merchant: Merchant
): string {
    return `${merchant.id} - ${merchant.name}`;
}
```

Import:

```
import {
    Merchant,
    getMerchantLabel
} from "./merchant.js";
```

The exact import extension depends on the project configuration and runtime.

### **8.18.2. Default exports**

```
export default class MerchantService {
    // Implementation
}
```

Import:

```
import MerchantService from "./merchant-service.js";
```

Use named exports where possible for explicit APIs and easier refactoring. Default exports remain useful for modules with one clear primary export.

### **8.18.3. Type-only imports**

```
import type { Merchant } from "./merchant.js";
```

Type-only imports clarify that a symbol is needed only during type checking.

They do not create an ordinary runtime import.

### **8.18.4. Type-only exports**

```
export type {
    Merchant,
    Transaction
};
```

This is useful for building libraries whose public API separates types and runtime values.

### **8.18.5. Re-exporting**

```
export { MerchantService } from "./merchant-service.js";

export type {
    Merchant,
    MerchantStatus
} from "./merchant-types.js";
```

This creates a controlled public module interface.

### **8.18.6. Barrel files**

A module may re-export other modules through an `index.ts` file.

```
export * from "./merchant.js";
export * from "./transaction.js";
export * from "./terminal.js";
```

Use barrel files carefully. Large or cyclic re-export structures can complicate module loading and dependency analysis.

### **8.18.7. ESM versus CommonJS**

| Property                     | ESM                 | CommonJS                                   |
| ---------------------------- | ------------------- | ------------------------------------------ |
| Import                       | `import`            | `require()`                                |
| Export                       | `export`            | `module.exports`                           |
| Standard                     | ECMAScript standard | Node.js-origin module system               |
| Browser support              | Native              | Requires bundling or compatibility tooling |
| Static module structure      | Yes                 | More dynamic                               |
| Typical new web applications | Preferred           | Less common                                |

TypeScript documentation emphasizes that syntax, module resolution, and emitted module format are separate aspects of module configuration.

[image](https://www.google.com/s2/favicons?domain=https://www.typescriptlang.org\&sz=32)

Modules+1



### **8.18.8. Avoid legacy namespaces for new applications**

Namespaces were historically used to organize related TypeScript declarations.

For most new application code, use ES modules.

Namespaces still appear in declaration files and older libraries, but module-based organization is generally the preferred modern approach.

# **8.19. Asynchronous programming**

Most web and backend applications perform asynchronous work:

- HTTP requests.
- Database queries.
- Redis operations.
- File access.
- Network connections.
- Timers.
- Background tasks.

TypeScript uses JavaScript's asynchronous programming model.

## **8.19.1. Callbacks**

```
function loadMerchant(
    id: string,
    callback: (merchant: Merchant | null) => void
): void {
    // Simulated asynchronous result
    setTimeout(() => {
        callback({
            id,
            name: "Example Store"
        });
    }, 100);
}
```

Callbacks work, but complex nested callbacks can become difficult to reason about.

## **8.19.2. Promises**

A Promise represents an operation that may complete successfully or fail in the future.

```
function loadMerchant(
    id: string
): Promise<Merchant> {
    return Promise.resolve({
        id,
        name: "Example Store"
    });
}
```

Promise states:

- Pending.
- Fulfilled.
- Rejected.

A Promise settles only once.

### **8.19.3. Promise chaining**

```
loadMerchant("M1001")
    .then((merchant) => {
        console.log(merchant.name);
    })
    .catch((error: unknown) => {
        console.error(error);
    });
```

### **8.19.4. Async and await**

```
async function main(): Promise<void> {
    const merchant = await loadMerchant("M1001");

    console.log(merchant.name);
}
```

An `async` function always returns a Promise.

### **8.19.5. Error handling**

```
async function getMerchant(
    id: string
): Promise<Merchant | null> {
    try {
        return await loadMerchant(id);
    } catch (error: unknown) {
        console.error(error);
        return null;
    }
}
```

Use `unknown` for caught errors and narrow them before accessing properties.

### **8.19.6. Promise.all**

Runs independent asynchronous operations concurrently.

```
const [merchant, transactions] = await Promise.all([
    getMerchantById("M1001"),
    getTransactions("M1001")
]);
```

If one Promise rejects, `Promise.all()` rejects.

### **8.19.7. Promise.allSettled**

Collects all outcomes:

```
const results = await Promise.allSettled([
    getMerchantById("M1001"),
    getMerchantById("M1002"),
    getMerchantById("M1003")
]);

for (const result of results) {
    if (result.status === "fulfilled") {
        console.log(result.value);
    } else {
        console.error(result.reason);
    }
}
```

### **8.19.8. Promise.race**

Returns the first Promise to settle, whether fulfilled or rejected.

```
const result = await Promise.race([
    fetchData(),
    timeoutAfter(5000)
]);
```

This does not automatically cancel the losing operation.

### **8.19.9. Promise.any**

Returns the first fulfilled Promise. It rejects only when all inputs reject.

```
const result = await Promise.any([
    fetchPrimary(),
    fetchReplica(),
    fetchBackup()
]);
```

### **8.19.10. Sequential versus concurrent operations**

Sequential:

```
const merchant = await getMerchant();
const transactions = await getTransactions();
const terminals = await getTerminals();
```

Each operation waits for the previous operation.

Concurrent:

```
const [merchant, transactions, terminals] =
    await Promise.all([
        getMerchant(),
        getTransactions(),
        getTerminals()
    ]);
```

Only run operations concurrently when they are independent and the expected load is acceptable.

### **8.19.11. Concurrency limits**

Do not blindly start thousands of requests using `Promise.all()`.

Use bounded concurrency when processing large datasets.

Conceptually:

```
Input records
    |
    v
Bounded worker pool
    |
    +---- Worker 1
    +---- Worker 2
    +---- Worker 3
    |
    v
Results
```

Use an established concurrency library or implement a tested worker pool.

### **8.19.12. Cancellation with AbortController**

Fetch-based operations can be cancelled using `AbortController`.

```
async function getTransactions(
    signal: AbortSignal
): Promise<Transaction[]> {
    const response = await fetch(
        "/api/transactions",
        { signal }
    );

    if (!response.ok) {
        throw new Error("Unable to load transactions");
    }

    return response.json();
}
```

Calling code:

```
const controller = new AbortController();

const promise = getTransactions(controller.signal);

// Cancel the request when no longer needed.
controller.abort();
```

Cancellation is particularly useful when users navigate away from a page or rapidly change search filters.

# **8.20. Error handling and result types**

JavaScript supports exceptions, but they are not always the clearest way to represent expected business failures.

For example, a merchant may not exist. That is often a normal application result rather than an exceptional infrastructure failure.

### **8.20.1. Exception-based approach**

```
async function findMerchant(
    id: string
): Promise<Merchant> {
    const merchant = await repository.findById(id);

    if (!merchant) {
        throw new Error("Merchant not found");
    }

    return merchant;
}
```

This is useful when exceptions naturally represent failures in a function's contract.

### **8.20.2. Result type**

A Result type explicitly represents success or failure.

```
type Result<T, E> =
    | {
        ok: true;
        value: T;
    }
    | {
        ok: false;
        error: E;
    };
```

Define business errors:

```
type MerchantError =
    | {
        code: "NOT_FOUND";
        message: string;
    }
    | {
        code: "SUSPENDED";
        message: string;
    }
    | {
        code: "INVALID_ID";
        message: string;
    };
```

Use it:

```
async function findMerchant(
    id: string
): Promise<Result<Merchant, MerchantError>> {
    if (!id.startsWith("M")) {
        return {
            ok: false,
            error: {
                code: "INVALID_ID",
                message: "Invalid merchant identifier"
            }
        };
    }

    const merchant = await repository.findById(id);

    if (!merchant) {
        return {
            ok: false,
            error: {
                code: "NOT_FOUND",
                message: "Merchant not found"
            }
        };
    }

    return {
        ok: true,
        value: merchant
    };
}
```

Handle the result:

```
const result = await findMerchant("M1001");

if (result.ok) {
    console.log(result.value.name);
} else {
    console.error(result.error.message);
}
```

This pattern provides an explicit result model.

### **8.20.3. Domain errors versus infrastructure errors**

Keep different error categories distinct:

| Error          | Example                     |
| -------------- | --------------------------- |
| Validation     | Invalid terminal ID         |
| Not found      | Merchant does not exist     |
| Authorization  | User lacks permission       |
| Business rule  | Merchant is suspended       |
| Conflict       | Duplicate idempotency key   |
| Infrastructure | PostgreSQL unavailable      |
| Network        | Upstream timeout            |
| Programming    | Unexpected null dereference |

Map expected errors to suitable API response codes at the application boundary.

Avoid exposing internal stack traces, database details, or secret-bearing messages to users.

# **8.21. DOM development with TypeScript**

TypeScript includes declarations for browser interfaces when the appropriate DOM library types are enabled.

This provides static typing for:

- `document`
- `window`
- HTML elements
- Browser events
- Fetch
- Storage
- Geolocation
- Observers
- Web Workers
- Other Web APIs

### **8.21.1. Querying elements**

```
const heading = document.querySelector("h1");

if (heading) {
    heading.textContent = "Payment Dashboard";
}
```

`querySelector()` can return `null`, so check the result.

### **8.21.2. Generic query selection**

```
const input = document.querySelector<HTMLInputElement>(
    "#merchant-id"
);

if (input) {
    console.log(input.value);
}
```

The generic parameter describes the expected element type.

It does not validate that the selector actually matched an input element at runtime.

### **8.21.3. Avoid unsafe assertions**

Weak:

```
const input = document.querySelector(
    "#merchant-id"
) as HTMLInputElement;
```

The assertion tells TypeScript to trust you, even if the element is missing or is not an input.

A safer approach checks the result:

```
const element = document.querySelector("#merchant-id");

if (!(element instanceof HTMLInputElement)) {
    throw new Error("Merchant ID input not found");
}

console.log(element.value);
```

### **8.21.4. Event typing**

```
const button = document.querySelector("#save-button");

if (button) {
    button.addEventListener("click", (event: MouseEvent) => {
        console.log(event.type);
    });
}
```

For input events:

```
const input =
    document.querySelector<HTMLInputElement>("#merchant-search");

input?.addEventListener("input", (event: Event) => {
    const target = event.currentTarget;

    if (target instanceof HTMLInputElement) {
        console.log(target.value);
    }
});
```

`currentTarget` identifies the element whose listener is executing. `target` can refer to a descendant that originated the event.

### **8.21.5. Creating DOM elements**

```
const message = document.createElement("p");

message.textContent = "Transaction processed.";

document.querySelector("main")?.append(message);
```

Use `textContent` when inserting plain text.

### **8.21.6. Form handling**

```
const form = document.querySelector<HTMLFormElement>(
    "#merchant-form"
);

form?.addEventListener("submit", (event: SubmitEvent) => {
    event.preventDefault();

    const formData = new FormData(form);

    const merchantName = formData.get("merchant_name");

    if (typeof merchantName !== "string") {
        console.error("Merchant name is required");
        return;
    }

    console.log(merchantName);
});
```

FormData values may be strings or `File` objects, so check their types before processing.

### **8.21.7. Event delegation**

For large or dynamically generated lists, attaching a listener to every child may be unnecessary.

```
const container = document.querySelector("#merchant-list");

container?.addEventListener("click", (event: MouseEvent) => {
    const target = event.target;

    if (!(target instanceof Element)) {
        return;
    }

    const button = target.closest<HTMLButtonElement>(
        "[data-action='view']"
    );

    if (!button || !container.contains(button)) {
        return;
    }

    const merchantId = button.dataset.merchantId;

    if (merchantId) {
        console.log(`View merchant ${merchantId}`);
    }
});
```

Event delegation uses a parent listener and identifies the originating control.

# **8.22. Working with APIs and external data**

This is one of the most important areas for professional TypeScript development.

### **8.22.1. A TypeScript interface does not validate JSON**

Consider:

```
interface Merchant {
    id: string;
    name: string;
    active: boolean;
}
```

This does not guarantee that an API response actually follows the interface.

For example:

```
{
    "id": 1001,
    "name": null,
    "active": "yes"
}
```

This is invalid for `Merchant`, even if the application attempts to assign it to that type.

### **8.22.2. Treat API responses as unknown**

```
const response: unknown = await fetchData();
```

Then validate the data.

A basic manual validator:

```
interface Merchant {
    id: string;
    name: string;
    active: boolean;
}

function isMerchant(value: unknown): value is Merchant {
    if (
        typeof value !== "object" ||
        value === null
    ) {
        return false;
    }

    const record = value as Record<string, unknown>;

    return (
        typeof record.id === "string" &&
        typeof record.name === "string" &&
        typeof record.active === "boolean"
    );
}
```

This is a runtime check. It is distinct from an interface declaration.

### **8.22.3. Runtime validation with Zod**

Zod is a TypeScript-oriented schema validation library.

Installation:

```
npm install zod
```

Define a schema:

```
import { z } from "zod";

const MerchantSchema = z.object({
    id: z.string().min(1),
    name: z.string().min(1),
    active: z.boolean()
});
```

Infer the TypeScript type:

```
type Merchant = z.infer<typeof MerchantSchema>;
```

Validate unknown data:

```
function parseMerchant(input: unknown): Merchant {
    return MerchantSchema.parse(input);
}
```

For non-throwing validation:

```
const result = MerchantSchema.safeParse(input);

if (result.success) {
    console.log(result.data.name);
} else {
    console.error(result.error.issues);
}
```

This connects static typing with runtime validation.

### **8.22.4. Validation with JSON Schema**

For systems using standardized API contracts, JSON Schema is another option.

A schema can be shared across languages and tools rather than being tied exclusively to TypeScript.

Ajv is a widely used JSON Schema validator.

A useful architecture is:

```
OpenAPI / JSON Schema
        |
        +---- Documentation
        |
        +---- Request validation
        |
        +---- Type/client generation
        |
        +---- Contract tests
```

For a multi-language system with Rust, Python, and TypeScript services, a language-neutral schema can reduce duplicated contract definitions.

### **8.22.5. Validation boundaries**

Validate data entering from:

- External APIs.
- Browser forms.
- WebSocket messages.
- MQTT payloads.
- Redis values.
- Environment variables.
- Files.
- Third-party SDKs.
- Untrusted persistent data.

TypeScript types are compile-time contracts. Runtime validation is needed when the actual value comes from outside the trusted, type-checked program.

# **8.23. HTTP requests with Fetch**

Fetch is the standard browser API for making HTTP requests.

### **8.23.1. Basic GET**

```
async function getMerchants(): Promise<Merchant[]> {
    const response = await fetch("/api/merchants");

    if (!response.ok) {
        throw new Error(
            `Request failed: ${response.status}`
        );
    }

    const data: unknown = await response.json();

    return MerchantArraySchema.parse(data);
}
```

This assumes `MerchantArraySchema` is a runtime validation schema corresponding to the expected response.

### **8.23.2. POST request**

```
async function createMerchant(
    merchant: Merchant
): Promise<Merchant> {
    const response = await fetch("/api/merchants", {
        method: "POST",
        headers: {
            "Content-Type": "application/json"
        },
        body: JSON.stringify(merchant)
    });

    if (!response.ok) {
        throw new Error(
            `Merchant creation failed: ${response.status}`
        );
    }

    const data: unknown = await response.json();

    return MerchantSchema.parse(data);
}
```

### **8.23.3. Request wrapper**

A reusable wrapper can centralize basic HTTP behavior.

```
type ApiError = {
    status: number;
    message: string;
};

async function apiRequest<T>(
    url: string,
    schema: z.ZodType<T>,
    options: RequestInit = {}
): Promise<T> {
    const response = await fetch(url, {
        ...options,
        headers: {
            Accept: "application/json",
            ...options.headers
        }
    });

    if (!response.ok) {
        const error: ApiError = {
            status: response.status,
            message: `HTTP request failed: ${response.status}`
        };

        throw new Error(error.message);
    }

    const data: unknown = await response.json();

    return schema.parse(data);
}
```

This helper validates the response at runtime.

A production HTTP client may additionally handle:

- Authentication.
- Request correlation IDs.
- Timeouts.
- Cancellation.
- Retry policies.
- Content types.
- Structured errors.
- Logging with sensitive-data redaction.
- Response parsing for non-JSON content.

### **8.23.4. Timeouts**

```
async function fetchWithTimeout(
    url: string,
    timeoutMs: number
): Promise<Response> {
    const controller = new AbortController();

    const timeout = setTimeout(() => {
        controller.abort();
    }, timeoutMs);

    try {
        return await fetch(url, {
            signal: controller.signal
        });
    } finally {
        clearTimeout(timeout);
    }
}
```

For a shared client, combine caller cancellation and timeout handling deliberately. Do not silently retry every error; retry policies should distinguish transient network failures, rate limits, server errors, and non-retryable client errors.

# **8.24. TypeScript for payment and fintech application models**

A good type system models business meaning, not just primitive JavaScript types.

### **8.24.1. Define domain identifiers**

```
type MerchantId = Brand<string, "MerchantId">;
type TerminalId = Brand<string, "TerminalId">;
type TransactionId = Brand<string, "TransactionId">;
```

This reduces accidental mixing of identifiers.

### **8.24.2. Model currency**

```
type CurrencyCode = "NPR" | "USD" | "EUR";

interface Money {
    currency: CurrencyCode;
    minorUnits: bigint;
}
```

A production system should define the currency scale and conversion policy. Currency minor-unit conventions are not universally identical.

### **8.24.3. Model payment status**

```
type PaymentStatus =
    | "PENDING"
    | "AUTHORIZED"
    | "CAPTURED"
    | "DECLINED"
    | "REVERSED";
```

Avoid free-form strings where the set of valid states is known.

### **8.24.4. Payment request**

```
interface PaymentRequest {
    requestId: string;
    idempotencyKey: string;

    merchantId: MerchantId;
    terminalId: TerminalId;

    amount: Money;

    transactionType:
        | "PURCHASE"
        | "REFUND"
        | "VOID";
}
```

### **8.24.5. Payment response**

```
type PaymentResponse =
    | {
        success: true;
        transactionId: TransactionId;
        status: "APPROVED";
        authorizationCode: string;
    }
    | {
        success: false;
        status: "DECLINED";
        responseCode: string;
        message: string;
    }
    | {
        success: false;
        status: "PENDING";
        referenceId: string;
    };
```

A discriminated union prevents code from assuming that every response has an authorization code.

### **8.24.6. Notification model**

For a terminal notification system:

```
interface TerminalNotification {
    messageId: string;
    terminalIds: TerminalId[];

    transaction: {
        transactionId: TransactionId;
        merchantName: string;
        transactionType: "PURCHASE" | "REFUND";
        status: "SUCCESS" | "FAILED" | "PENDING";
        amount: Money;
    };

    occurredAt: string;
}
```

Use an ISO 8601 timestamp with an explicit time-zone design. A `string` type by itself does not ensure a valid timestamp.

### **8.24.7. Event types**

```
type PaymentEvent =
    | {
        eventType: "payment.authorized";
        transactionId: TransactionId;
        amount: Money;
        occurredAt: string;
    }
    | {
        eventType: "payment.declined";
        transactionId: TransactionId;
        responseCode: string;
        occurredAt: string;
    }
    | {
        eventType: "payment.reversed";
        transactionId: TransactionId;
        originalTransactionId: TransactionId;
        occurredAt: string;
    };
```

Event types should be versioned and shared through a controlled contract process.

### **8.24.8. API boundary design**

For payment services, TypeScript can model:

- Request DTOs.
- Response DTOs.
- Domain entities.
- API error models.
- Event contracts.
- State transitions.
- Validation schemas.

However, a TypeScript type does not replace:

- Server-side authorization.
- Database constraints.
- Idempotency enforcement.
- Cryptographic validation.
- Transaction isolation.
- Audit logging.
- Reconciliation.
- PCI DSS controls where applicable.

Keep domain invariants enforced at the appropriate authoritative backend boundary.

# **8.25. TypeScript backend development with Node.js**

TypeScript can be used for backend services through Node.js and its ecosystem.

Typical application components:

- HTTP server.
- Request validation.
- Authentication and authorization.
- Business services.
- Database repositories.
- Cache clients.
- Event publishers.
- Logging and observability.

### **8.25.1. Common frameworks**

| Framework | Characteristics                                 |
| --------- | ----------------------------------------------- |
| Express   | Minimalist HTTP framework                       |
| Fastify   | Performance-oriented HTTP framework             |
| NestJS    | Structured modular application framework        |
| Koa       | Middleware-oriented framework                   |
| Hono      | Lightweight web framework for multiple runtimes |

Select a framework based on application needs, team experience, ecosystem support, and operational requirements.

### **8.25.2. Layered architecture**

```
HTTP Controller
      |
      v
Application Service
      |
      v
Domain Model
      |
      +---- Repository Interface
      |
      +---- Event Publisher Interface
      |
      v
Infrastructure Implementations
      |
      +---- PostgreSQL
      +---- Redis
      +---- MQTT
      +---- External APIs
```

This keeps HTTP-specific concerns separate from business logic.

### **8.25.3. Express-style typed handler**

A simplified example:

```
interface CreateMerchantRequest {
    name: string;
    currency: "NPR" | "USD";
}

function validateMerchantRequest(
    body: unknown
): CreateMerchantRequest {
    return CreateMerchantSchema.parse(body);
}
```

The route should:

1. Receive the HTTP request.
2. Authenticate the caller.
3. Authorize the operation.
4. Validate the payload.
5. Call the application service.
6. Return a controlled response.
7. Record appropriate observability events.

### **8.25.4. Dependency injection**

An application service can receive dependencies through its constructor:

```
class PaymentService {
    constructor(
        private readonly repository: PaymentRepository,
        private readonly publisher: PaymentEventPublisher,
        private readonly logger: Logger
    ) {}

    async process(
        request: PaymentRequest
    ): Promise<PaymentResponse> {
        this.logger.info("Payment processing started");

        return this.repository.process(request);
    }
}
```

The example shows dependency boundaries; a real implementation must handle transaction execution, duplicate requests, business validation, and publication consistency.

### **8.25.5. PostgreSQL integration**

A TypeScript service might use a PostgreSQL driver or query builder.

Important approaches include:

- `pg` (node-postgres).
- Prisma.
- Drizzle ORM.
- TypeORM.
- Knex.

Choose tooling according to transaction requirements, migration workflow, type safety, performance, and SQL control.

Do not confuse generated TypeScript database types with runtime database constraints. PostgreSQL remains responsible for enforcing its actual schema and transaction rules.

### **8.25.6. Redis integration**

Redis can support:

- Caching.
- Rate limiting.
- Temporary session state.
- Terminal presence.
- Coordination.
- Streams.

Use a suitable Redis client and define connection timeouts, retry behavior, and error handling centrally.

### **8.25.7. MQTT integration**

A TypeScript backend can publish terminal events using an MQTT client.

The application should define:

- Topic naming rules.
- Message schema.
- QoS expectations.
- Retained-message behavior.
- Authentication and TLS.
- Device authorization.
- Duplicate handling.
- Message expiry and delivery policy.

TypeScript message interfaces should be paired with runtime validation at the boundary.

# **8.26. TypeScript in Angular**

Angular is a TypeScript-first frontend framework.

Its component, service, dependency-injection, routing, forms, and application architecture use TypeScript extensively.

### **8.26.1. Angular component**

```
import { Component } from "@angular/core";

@Component({
    selector: "app-merchant",
    templateUrl: "./merchant.html",
    styleUrl: "./merchant.css"
})
export class MerchantComponent {
    merchantName = "Example Store";

    status:
        | "ACTIVE"
        | "SUSPENDED"
        | "PENDING" = "ACTIVE";
}
```

Template:

```
<section>
    <h1>{{ merchantName }}</h1>

    <p>Current Status: {{ status }}</p>
</section>
```

### **8.26.2. Angular services**

```
import { Injectable } from "@angular/core";

@Injectable({
    providedIn: "root"
})
export class MerchantService {
    // Service behavior
}
```

Services normally encapsulate shared application operations such as:

- API communication.
- Business-facing data access.
- State management.
- Configuration.
- Logging.
- Domain-specific application workflows.

### **8.26.3. Dependency injection**

Angular uses dependency injection to provide services to components and other services.

A component can consume a service using Angular's supported injection APIs.

This promotes separation of concerns and testability.

### **8.26.4. Strict template checking**

Angular does not only check TypeScript class files. It can also type-check expressions and bindings in HTML templates.

For example, it can identify:

- Invalid template property access.
- Incorrect component input types.
- Incorrect event types.
- Nullable values.
- Incorrect embedded view expressions.

Angular's current documentation states that strict template checking is enabled by default unless configured otherwise. The `strictTemplates` setting enables deeper checking of bindings, embedded views, and event types.

[image](https://www.google.com/s2/favicons?domain=https://angular.dev\&sz=32)

Angular



Illustrative Angular configuration:

```
{
  "angularCompilerOptions": {
    "strictTemplates": true
  }
}
```

### **8.26.5. Typed reactive forms**

Angular supports typed reactive forms.

Conceptually:

```
import {
    FormControl,
    FormGroup
} from "@angular/forms";

const merchantForm = new FormGroup({
    name: new FormControl(""),
    currency: new FormControl("NPR"),
    active: new FormControl(true)
});
```

Typed forms improve confidence when reading or updating form values.

### **8.26.6. RxJS and TypeScript**

Angular integrates extensively with RxJS.

Example:

```
import { Observable } from "rxjs";

interface Merchant {
    id: string;
    name: string;
}

function loadMerchants(): Observable<Merchant[]> {
    return merchantApi.getMerchants();
}
```

RxJS provides a model for asynchronous event streams and operators for transforming, combining, retrying, and coordinating them.

Important operators include:

| Operator               | Purpose                                           |
| ---------------------- | ------------------------------------------------- |
| `map`                  | Transform values                                  |
| `filter`               | Select values                                     |
| `tap`                  | Side-effect observation                           |
| `switchMap`            | Switch to a new inner stream                      |
| `mergeMap`             | Run multiple inner streams concurrently           |
| `concatMap`            | Process inner streams sequentially                |
| `exhaustMap`           | Ignore new inputs while current inner stream runs |
| `catchError`           | Handle errors                                     |
| `retry`                | Retry failed streams                              |
| `debounceTime`         | Delay until input becomes quiet                   |
| `distinctUntilChanged` | Ignore consecutive equal values                   |

Use observable operators according to the concurrency and cancellation semantics actually required.

### **8.26.7. Angular typing best practices**

- Keep `strict` enabled where supported.
- Keep `strictTemplates` enabled.
- Type API boundaries.
- Use typed forms.
- Avoid `any`.
- Model UI states as discriminated unions where useful.
- Prefer services for shared behavior.
- Keep component responsibilities bounded.
- Follow Angular's supported TypeScript version range.

# **8.27. TypeScript testing**

TypeScript does not remove the need for testing.

Static types catch many programming errors, but they do not prove that business behavior is correct.

### **8.27.1. Unit testing**

A unit test verifies a small part of application behavior.

For example:

```
function calculateFee(
    amountMinorUnits: bigint,
    feeBasisPoints: bigint
): bigint {
    return (
        amountMinorUnits * feeBasisPoints
    ) / 10000n;
}
```

A basic test using a Vitest-style API:

```
import { describe, it, expect } from "vitest";

describe("calculateFee", () => {
    it("calculates a percentage fee", () => {
        const fee = calculateFee(
            100000n,
            100n
        );

        expect(fee).toBe(1000n);
    });
});
```

This example uses integer arithmetic and a basis-point representation. A production implementation should define rounding behavior, currency scaling, and fee policy explicitly.

### **8.27.2. Common testing tools**

| Tool             | Purpose                    |
| ---------------- | -------------------------- |
| Vitest           | Unit and component testing |
| Jest             | Unit testing               |
| Mocha            | Test framework             |
| Node test runner | Built-in Node.js testing   |
| Testing Library  | UI behavior testing        |
| Playwright       | Browser end-to-end testing |
| Cypress          | Browser end-to-end testing |
| MSW              | API request mocking        |

### **8.27.3. Type tests**

Sometimes the type contract itself needs testing.

Type-level tests can check whether:

- A value is assignable to a public interface.
- An invalid value is rejected.
- A generic type resolves as expected.
- A library's public types stay compatible.

Useful tools include `tsd`, `expect-type`, and compile-time test fixtures.

### **8.27.4. Integration tests**

Test integration among:

- HTTP controllers.
- PostgreSQL repositories.
- Redis clients.
- MQTT publishers.
- External API clients.
- Authentication middleware.

### **8.27.5. Contract testing**

For systems with several services, verify that providers and consumers agree on request, response, and event contracts.

OpenAPI, JSON Schema, and generated types can help reduce drift.

### **8.27.6. End-to-end tests**

A browser-based test may validate a complete user journey:

```
Sign in
   |
   v
Open merchant page
   |
   v
Search merchant
   |
   v
View merchant details
   |
   v
Change configuration
   |
   v
Verify updated result
```

Type correctness does not replace user-flow testing.

# **8.28. Build tooling and compilation**

TypeScript development usually involves several cooperating tools.

### **8.28.1. TypeScript compiler (**`tsc`**)**

The compiler can:

- Type-check source.
- Transform TypeScript syntax.
- Emit JavaScript.
- Emit declaration files.
- Generate source maps.
- Build multi-project configurations.

Commands:

```
npx tsc
```

```
npx tsc --noEmit
```

```
npx tsc --watch
```

```
npx tsc --build
```

### **8.28.2. Bundlers and development tools**

| Tool        | Typical role                                           |
| ----------- | ------------------------------------------------------ |
| Vite        | Frontend development and bundling                      |
| esbuild     | Fast JavaScript/TypeScript transformation and bundling |
| Rollup      | Module bundling                                        |
| webpack     | Application bundling                                   |
| Parcel      | Bundling with automatic configuration                  |
| Angular CLI | Angular application build and development              |
| tsx         | TypeScript execution for Node.js development           |

Some tools transpile TypeScript without performing the complete TypeScript type check.

For example, a project using an efficient bundler may have two commands:

```
npm run build
npm run typecheck
```

This separation ensures that faster transformation does not accidentally replace static type checking.

### **8.28.3. Package scripts**

Example:

```
{
  "scripts": {
    "dev": "vite",
    "build": "vite build",
    "typecheck": "tsc --noEmit",
    "test": "vitest run",
    "test:watch": "vitest"
  }
}
```

The exact scripts depend on the selected framework and toolchain.

### **8.28.4. TypeScript 7 in toolchains**

TypeScript 7.0's native compiler improves performance, but its transition has toolchain implications.

Before upgrading:

1. Check framework compatibility.
2. Check language service integration.
3. Check linting and build tooling.
4. Check whether tools import the TypeScript compiler API.
5. Verify declaration generation.
6. Run the complete test suite.
7. Confirm production build output.
8. Pin the tested version.

This is particularly important for Angular applications and tools that integrate closely with the compiler.

# **8.29. TypeScript declaration files and library development**

Declaration files describe the types exposed by JavaScript libraries.

They normally have a `.d.ts` extension.

### **8.29.1. A simple declaration file**

Suppose an ordinary JavaScript module exposes:

```
export function calculateTax(amount, rate) {
    return amount * rate;
}
```

A declaration:

```
export function calculateTax(
    amount: number,
    rate: number
): number;
```

The declaration allows TypeScript to understand the JavaScript module's public contract.

### **8.29.2. Declaration generation**

Enable:

```
{
    "compilerOptions": {
        "declaration": true,
        "declarationMap": true,
        "outDir": "./dist"
    }
}
```

The compiler can emit JavaScript and corresponding declarations.

### **8.29.3. Declaration files in libraries**

A reusable library might export:

```
export interface Merchant {
    id: string;
    name: string;
}

export declare class MerchantClient {
    getMerchant(id: string): Promise<Merchant>;
}
```

The consumer uses the declaration file for type checking without needing the original implementation source.

### **8.29.4. DefinitelyTyped and**`@types`

For JavaScript libraries that do not include their own TypeScript declarations, definitions may be available through DefinitelyTyped.

Example:

```
npm install --save-dev @types/node
```

The actual required type package depends on the library.

Some modern packages include their own TypeScript declarations, so check the package before installing a separate `@types` dependency.

Official resource: [TypeScript Declaration Files Handbook](https://www.typescriptlang.org/docs/handbook/declaration-files/introduction.html)

# **8.30. TypeScript security practices**

TypeScript can help detect programming mistakes, but it does not automatically secure an application.

### **8.30.1. Avoid**`any`

Weak:

```js
function processResponse(data: any): void {
    console.log(data.transaction.status);
}
```

Better:

```js
function processResponse(data: unknown): void {
    if (
        typeof data !== "object" ||
        data === null
    ) {
        throw new TypeError("Invalid response");
    }
}
```

Then validate the actual fields.

### **8.30.2. Treat user input as untrusted**

```js
const input: unknown = JSON.parse(
    requestBody
);
```

Parse and validate before using it.

Do not assume that a TypeScript interface ensures the request body matches it.

### **8.30.3. Avoid unsafe type assertions**

Weak:

```js
const merchant =
    response as Merchant;
```

Better:

```js
const merchant =
    MerchantSchema.parse(response);
```

### **8.30.4. Avoid exposing secrets**

Do not place credentials or sensitive cryptographic material in:

- Frontend TypeScript constants.
- Bundled JavaScript.
- Environment variables exposed to the browser.
- Source maps accessible to unauthorized users.
- Error messages.
- Console logs.

Any value embedded in client-side JavaScript should be considered accessible to the user.

### **8.30.5. Authentication and authorization**

TypeScript can model permissions:

```js
type Role = "ADMIN" | "OPERATOR" | "VIEWER";

type Permission =
    | "merchant:read"
    | "merchant:update"
    | "transaction:read"
    | "transaction:refund";
```

But a frontend permission model is not an enforcement boundary.

The backend must verify authorization for every protected operation.

### **8.30.6. Safe serialization**

Do not serialize arbitrary application objects without controlling what is exposed.

Build explicit DTOs:

```js
interface MerchantPublicResponse {
    id: string;
    name: string;
    status: string;
}

function toPublicMerchant(
    merchant: InternalMerchant
): MerchantPublicResponse {
    return {
        id: merchant.id,
        name: merchant.name,
        status: merchant.status
    };
}
```

This is safer than returning a complex internal object containing fields that should not be exposed.

### **8.30.7. Dependency security**

Use:

- Lockfiles.
- Dependency review.
- Automated vulnerability scanning.
- Controlled upgrades.
- Package provenance checks where available.
- Private registries where appropriate.
- Reproducible build processes.

TypeScript's static type system does not protect against malicious or vulnerable third-party packages.

# **8.31. Professional TypeScript development practices**

## **Type design**

- Enable strict type checking.
- Prefer inference when the type is obvious.
- Avoid unnecessary explicit annotations.
- Prefer `unknown` to `any` at untrusted boundaries.
- Use literal unions for known sets of values.
- Model states with discriminated unions.
- Use generics when they preserve meaningful relationships.
- Use readonly types where appropriate.
- Avoid unnecessarily complex conditional types.
- Use branded types where identifiers must not be mixed.

## **Application architecture**

- Organize modules around domain responsibilities.
- Separate DTOs from internal domain models.
- Separate infrastructure from business logic.
- Use interfaces for replaceable dependencies.
- Keep reusable libraries independent.
- Avoid circular dependencies.
- Avoid deeply coupled inheritance trees.
- Define clear module public APIs.

## **Runtime safety**

- Validate API responses.
- Validate environment variables.
- Validate message payloads.
- Validate data from files and storage.
- Check nullable values.
- Avoid unsafe type assertions.
- Handle expected errors explicitly.
- Apply cancellation and timeout handling.

## **Frontend development**

- Use semantic HTML.
- Keep DOM manipulation controlled.
- Use appropriate framework abstractions.
- Type event handlers correctly.
- Keep forms strongly typed.
- Validate input at runtime.
- Respect browser compatibility.
- Avoid exposing secrets in bundles.

## **Backend development**

- Define request and response contracts.
- Enforce authorization on the server.
- Use database constraints.
- Implement durable idempotency.
- Keep business logic separate from HTTP handling.
- Use connection pools.
- Handle downstream timeouts.
- Log with correlation IDs.
- Redact sensitive data.
- Use integration and contract tests.

## **Build and delivery**

- Pin compatible tool versions.
- Use a lockfile.
- Run type checking in CI.
- Run tests in CI.
- Scan dependencies.
- Generate production builds.
- Review source-map exposure.
- Test deployment artifacts.

# **8.32. Practical TypeScript project — Payment management client**

This project combines the core concepts into a small, layered application.

### **8.32.1. Project structure**

```
payment-client/
├── src/
│   ├── types/
│   │   ├── merchant.ts
│   │   └── transaction.ts
│   │
│   ├── schemas/
│   │   ├── merchant-schema.ts
│   │   └── transaction-schema.ts
│   │
│   ├── api/
│   │   └── http-client.ts
│   │
│   ├── services/
│   │   ├── merchant-service.ts
│   │   └── transaction-service.ts
│   │
│   ├── ui/
│   │   └── dashboard.ts
│   │
│   └── index.ts
│
├── tests/
├── package.json
└── tsconfig.json
```

### **8.32.2. Domain model**

`types/merchant.ts`:

```js
export type MerchantStatus =
    | "ACTIVE"
    | "SUSPENDED"
    | "PENDING";

export interface Merchant {
    id: string;
    name: string;
    currency: "NPR" | "USD";
    status: MerchantStatus;
}
```

### **8.32.3. Runtime schema**

`schemas/merchant-schema.ts`:

```js
import { z } from "zod";

export const MerchantSchema = z.object({
    id: z.string().min(1),
    name: z.string().min(1),

    currency: z.enum([
        "NPR",
        "USD"
    ]),

    status: z.enum([
        "ACTIVE",
        "SUSPENDED",
        "PENDING"
    ])
});

export type Merchant =
    z.infer<typeof MerchantSchema>;

export const MerchantArraySchema =
    z.array(MerchantSchema);
```

### **8.32.4. HTTP client**

`api/http-client.ts`:

```js
export class ApiError extends Error {
    constructor(
        public readonly status: number,
        message: string
    ) {
        super(message);
        this.name = "ApiError";
    }
}

export async function getJson<T>(
    url: string,
    schema: {
        parse(value: unknown): T;
    },
    signal?: AbortSignal
): Promise<T> {
    const response = await fetch(url, {
        method: "GET",
        headers: {
            Accept: "application/json"
        },
        signal
    });

    if (!response.ok) {
        throw new ApiError(
            response.status,
            `Request failed: ${response.status}`
        );
    }

    const data: unknown = await response.json();

    return schema.parse(data);
}
```

### **8.32.5. Merchant service**

`services/merchant-service.ts`:

```js
import {
    MerchantArraySchema,
    Merchant
} from "../schemas/merchant-schema.js";

import { getJson } from "../api/http-client.js";

export class MerchantService {
    async getAll(
        signal?: AbortSignal
    ): Promise<Merchant[]> {
        return getJson(
            "/api/merchants",
            MerchantArraySchema,
            signal
        );
    }
}
```

### **8.32.6. Dashboard logic**

`ui/dashboard.ts`:

```js
import { MerchantService } from "../services/merchant-service.js";

type DashboardState =
    | {
        status: "loading";
    }
    | {
        status: "success";
        merchants: Awaited<
            ReturnType<MerchantService["getAll"]>
        >;
    }
    | {
        status: "error";
        message: string;
    };

async function loadDashboard(): Promise<DashboardState> {
    const service = new MerchantService();

    try {
        const merchants = await service.getAll();

        return {
            status: "success",
            merchants
        };

    } catch (error: unknown) {
        return {
            status: "error",
            message: error instanceof Error
                ? error.message
                : "Unexpected error"
        };
    }
}
```

### **8.32.7. Application entry point**

`index.ts`:

```js
import { loadDashboard } from "./ui/dashboard.js";

async function main(): Promise<void> {
    const state = await loadDashboard();

    switch (state.status) {
        case "loading":
            console.log("Loading...");
            break;

        case "success":
            console.log(
                `Loaded ${state.merchants.length} merchants`
            );
            break;

        case "error":
            console.error(state.message);
            break;
    }
}

main().catch((error: unknown) => {
    console.error("Application failed", error);
});
```

This project demonstrates:

- Domain types.
- Runtime validation.
- ES modules.
- Generic HTTP handling.
- Typed services.
- Promise-based execution.
- Error handling.
- Discriminated unions.
- Separation of concerns.

A real frontend would additionally render the state into the DOM or Angular component template.

# **8.33. Practical exercises**

These exercises progress from language basics into production-oriented application design.

### **Exercise 1 — Language fundamentals**

Implement:

- Typed variables.
- Functions.
- Arrays.
- Tuples.
- Object types.
- Unions.
- Intersections.

### **Exercise 2 — Merchant domain model**

Model:

- Merchant.
- Merchant contact.
- Merchant address.
- Merchant status.
- Terminal.
- Currency.
- Settlement configuration.

Use interfaces, aliases, optional properties, and literal types.

### **Exercise 3 — Generic repository**

Build a generic repository interface supporting:

- Create.
- Find by ID.
- Update.
- Delete.
- List.

Create separate implementations for merchants and terminals.

### **Exercise 4 — Result-based error handling**

Build a Result type for:

- Merchant not found.
- Invalid terminal.
- Duplicate request.
- Authorization failure.
- Unexpected infrastructure error.

### **Exercise 5 — API response validation**

Create schemas for:

- Merchant response.
- Transaction response.
- Payment request.
- Terminal notification.

Test valid and invalid JSON payloads.

### **Exercise 6 — Payment service**

Implement:

- Payment request validation.
- Amount validation.
- Idempotency handling.
- Transaction status modeling.
- Typed error responses.
- Logging interface.

Do not assume a frontend validation check is sufficient for a payment operation.

### **Exercise 7 — Async request management**

Implement:

- API calls.
- Timeouts.
- Cancellation.
- Retry for selected transient failures.
- Concurrent loading.
- Error reporting.

### **Exercise 8 — Angular application**

Build an Angular merchant dashboard with:

- Typed components.
- Typed services.
- Strict templates.
- Reactive forms.
- Observable-based API operations.
- Strongly typed UI state.

### **Exercise 9 — Backend application**

Build a Node.js TypeScript API with:

- HTTP routes.
- Authentication.
- Request validation.
- Application services.
- PostgreSQL repository.
- Redis cache.
- Structured logging.

### **Exercise 10 — Contract generation**

Use OpenAPI or JSON Schema to generate or validate:

- API request models.
- API response models.
- Client interfaces.
- Validation rules.
- Contract tests.

### **Exercise 11 — TypeScript library**

Create a small reusable library and publish:

- Runtime JavaScript.
- Declaration files.
- Type-safe public exports.
- Documentation.
- Versioned package.
- Automated tests.

### **Exercise 12 — Production readiness**

Create CI checks for:

- Type checking.
- Unit tests.
- Integration tests.
- Linting.
- Dependency scanning.
- Build verification.
- API contract compatibility.

# **8.34. Knowledge assessment**

**Fundamentals**

1. What is TypeScript, and how does it relate to JavaScript?
2. What does it mean that TypeScript types are erased?
3. What is static type checking?
4. What is type inference?
5. What is the difference between `unknown` and `any`?
6. What is the purpose of `never`?
7. What is structural typing?
8. What is the difference between a type alias and an interface?

**Type system**

9. What is a union type?
10. What is an intersection type?
11. What are literal types?
12. What is a discriminated union?
13. What is type narrowing?
14. What is a user-defined type guard?
15. What does `keyof` do?
16. What is indexed access typing?
17. What are conditional types?
18. What are mapped types?
19. What is the purpose of `infer`?
20. What does `as const` do?

**Functions and generics**

21. What is a function signature?
22. What are optional and default parameters?
23. What is the purpose of function overloads?
24. What is a generic type parameter?
25. What is a generic constraint?
26. How does a generic repository work?
27. When should you use a generic versus a union?
28. What is the difference between a type assertion and a type guard?

**Objects and classes**

29. What is the purpose of `readonly`?
30. What is the difference between optional and nullable properties?
31. What are index signatures?
32. What is the difference between `private` and `#private`?
33. What is an abstract class?
34. What does `implements` do?
35. Why is composition often preferable to deep inheritance?

**Asynchronous programming**

36. What is a Promise?
37. What does `async` do?
38. What is the difference between `Promise.all()` and `Promise.allSettled()`?
39. How does `AbortController` work?
40. Why should concurrency be bounded?

**Application development**

41. Why are TypeScript interfaces not runtime validation?
42. How can Zod or JSON Schema validate API responses?
43. Why should unknown external data be treated as `unknown`?
44. What is the purpose of declaration files?
45. What is ESM?
46. How does TypeScript integrate with Angular?
47. What is strict template checking?
48. What is the difference between transpilation and type checking?
49. What is a discriminated application state?
50. How would you design a type-safe payment API client?

**Production engineering**

51. How should environment variables be validated?
52. How should errors be categorized?
53. What are the limitations of client-side validation?
54. Why is a frontend permission check not sufficient authorization?
55. How should monetary values be represented?
56. How can OpenAPI and generated types reduce contract drift?
57. What should be tested before upgrading TypeScript?
58. Why are compiler API integrations important when migrating to a new major version?
59. How would you organize a large Angular TypeScript application?
60. How would you create a secure, maintainable TypeScript payment service?

# **8.35. Further reading and official references**

| Resource                                                                                                                     | Focus                                           |
| ---------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------- |
| [TypeScript Handbook](https://www.typescriptlang.org/docs/handbook/?utm_source=chatgpt.com)                                  | Main language guide                             |
| [TypeScript official blog](https://devblogs.microsoft.com/typescript/?utm_source=chatgpt.com)                                | Release announcements and language developments |
| [Everyday Types](https://www.typescriptlang.org/docs/handbook/2/everyday-types.html?utm_source=chatgpt.com)                  | Core types                                      |
| [Narrowing](https://www.typescriptlang.org/docs/handbook/2/narrowing?utm_source=chatgpt.com)                                 | Type guards and discriminated unions            |
| [More on Functions](https://www.typescriptlang.org/docs/handbook/2/functions.html?utm_source=chatgpt.com)                    | Function signatures and overloads               |
| [Generics](https://www.typescriptlang.org/docs/handbook/2/generics.html?utm_source=chatgpt.com)                              | Generic programming                             |
| [Creating Types from Types](https://www.typescriptlang.org/docs/handbook/2/types-from-types.html?utm_source=chatgpt.com)     | Advanced type manipulation                      |
| [Utility Types](https://www.typescriptlang.org/docs/handbook/utility-types?utm_source=chatgpt.com)                           | Built-in type transformations                   |
| [Classes](https://www.typescriptlang.org/docs/handbook/2/classes.html?utm_source=chatgpt.com)                                | Object-oriented features                        |
| [Modules](https://www.typescriptlang.org/docs/handbook/2/modules.html?utm_source=chatgpt.com)                                | ESM and module organization                     |
| [Strict compiler option](https://www.typescriptlang.org/tsconfig/strict.html?utm_source=chatgpt.com)                         | Strict type checking                            |
| [Module resolution](https://www.typescriptlang.org/tsconfig/moduleResolution?utm_source=chatgpt.com)                         | Bundler and Node module resolution              |
| [Declaration files](https://www.typescriptlang.org/docs/handbook/declaration-files/introduction.html?utm_source=chatgpt.com) | Publishing typed libraries                      |
| [Angular version compatibility](https://angular.dev/reference/versions?utm_source=chatgpt.com)                               | Angular and TypeScript compatibility            |
| [Angular template type checking](https://angular.dev/tools/cli/template-typecheck?utm_source=chatgpt.com)                    | Strict Angular templates                        |
| [TypeScript Playground](https://www.typescriptlang.org/play/?utm_source=chatgpt.com)                                         | Experiment with code                            |

## **Part 08 — Completion checkpoint**

The most important lesson is that TypeScript is not simply JavaScript with annotations. Its real value comes from using a type system to make relationships and constraints explicit across a growing codebase.

For professional application development, prioritize:

1. Understand JavaScript runtime behavior; TypeScript does not replace JavaScript fundamentals.
2. Enable strict type checking and handle nullability explicitly.
3. Prefer `unknown` and runtime validation at external boundaries.
4. Model business states with literal unions and discriminated unions.
5. Use generics to preserve meaningful type relationships.
6. Use modules and clearly defined interfaces to organize application architecture.
7. Handle asynchronous operations, cancellation, and errors deliberately.
8. Keep frontend validation separate from backend enforcement.
9. Treat API schemas as cross-service contracts.
10. Pin framework-compatible toolchain versions and verify compiler integrations before major upgrades.

For payment and IoT systems, TypeScript can provide strongly modeled requests, responses, terminal events, and application states. It must still work alongside server-side validation, authorization, database constraints, idempotency, transaction management, and security controls.
