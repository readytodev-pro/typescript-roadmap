# TypeScript Roadmap 2026

> **A practical roadmap for JavaScript developers learning TypeScript.** Covers types, interfaces, generics, decorators, and real-world usage. Includes common mistakes and how to avoid them.

[![Stars](https://img.shields.io/github/stars/readytodev-pro/typescript-roadmap?style=for-the-badge&color=6366f1)](https://github.com/readytodev-pro/typescript-roadmap/stargazers)
[![Website](https://img.shields.io/badge/%F0%9F%8C%90_Interactive_Version-readytodev.pro-22c55e?style=for-the-badge)](https://readytodev.pro/roadmaps/typescript)
[![License](https://img.shields.io/badge/License-MIT-f59e0b?style=for-the-badge)](./LICENSE)

---

## Who Is This For?

This roadmap is for you if:

- You know JavaScript and want to add TypeScript to your skill set
- You've tried TypeScript but kept fighting the compiler and gave up
- You work on a codebase that uses TypeScript but don't fully understand what's happening
- You want to go beyond basic type annotations and actually understand the type system

> **This is the text version.** For the full interactive experience with progress tracking and curated resources - visit **[readytodev.pro/roadmaps/typescript](https://readytodev.pro/roadmaps/typescript)**

---

## Before You Start

TypeScript is a superset of JavaScript. Every valid JavaScript file is a valid TypeScript file. You don't learn TypeScript instead of JavaScript - you add a type system on top of JavaScript you already know.

**You need solid JavaScript before TypeScript is useful.** If these feel unfamiliar, learn them first:

- [ ] Functions, arrow functions, default parameters, rest/spread
- [ ] Destructuring - objects and arrays
- [ ] `Array.prototype` methods: `map`, `filter`, `reduce`
- [ ] Modules: `import` / `export`
- [ ] Promises and `async/await`
- [ ] Classes, `extends`, `super`
- [ ] `typeof`, `instanceof`, and type coercion

> TypeScript makes your JavaScript safer. It doesn't teach you JavaScript.

---

## Why TypeScript

Before investing the time, understand what you're actually getting:

**What TypeScript gives you:**
- Catch bugs at compile time, not at runtime in production
- Autocomplete and inline documentation from your IDE
- Refactoring safety - rename a function, see every call site that breaks
- Self-documenting code - types communicate intent without comments
- Confidence when working in large codebases you didn't write

**What TypeScript doesn't give you:**
- Runtime type safety - TypeScript types are erased after compilation
- Protection from every bug - logic errors, network failures, null at runtime from APIs
- A slower development workflow - modern tooling makes the overhead minimal

---

## Realistic Timeline

| Your Pace | Time to Comfortable TypeScript |
|---|---|
| 1 hour/day | ~3-4 months |
| 2-3 hours/day | ~4-6 weeks |
| Full-time | ~2 weeks |

"Comfortable" means: you can type a real codebase without fighting the compiler. Expert-level TypeScript (conditional types, template literal types, type-level programming) takes much longer.

---

## The Roadmap

### PHASE 1 - Setup and Mental Model

*Duration: 2-3 days*
*Goal: Understand what TypeScript is doing and get it running*

#### What TypeScript Actually Does

- [ ] TypeScript is a compiler, not a runtime - it outputs plain JavaScript
- [ ] The TypeScript compiler (`tsc`) does two things: type checking and transpilation
- [ ] Types exist only during compilation - they are completely erased in the output
- [ ] TypeScript cannot prevent runtime errors from API responses, user input, or DOM values

#### Setup

- [ ] Installing TypeScript: `npm install -g typescript` or as a dev dependency
- [ ] `tsconfig.json` - the configuration file, what the key options mean
- [ ] `tsc --init` - generating a starter config
- [ ] Running the compiler: `tsc` and `tsc --watch`
- [ ] `ts-node` - running TypeScript directly without compiling first
- [ ] Setting up with Vite: `npm create vite@latest` with TypeScript template
- [ ] VS Code TypeScript integration - it uses TypeScript by default, no plugins needed

#### Key `tsconfig.json` Options to Know

```json
{
  "compilerOptions": {
    "target": "ES2022",        // output JavaScript version
    "module": "ESNext",        // module format
    "strict": true,            // enable all strict checks - always use this
    "noUncheckedIndexedAccess": true, // arr[0] returns T | undefined, not T
    "moduleResolution": "bundler",    // for Vite / modern bundlers
    "outDir": "./dist",        // where compiled JS goes
    "rootDir": "./src"         // where your TS source lives
  }
}
```

> Always enable `strict: true` from day one. It catches the errors that matter most.

**Milestone:** Set up a TypeScript project with Vite or `ts-node`. Write a typed function, run the compiler, read the output JavaScript, and confirm the types are gone.

---

### PHASE 2 - Basic Types

*Duration: 1 week*
*Goal: Annotate variables, function parameters, and return values*

#### Primitive Types

- [ ] `string`, `number`, `boolean` - the three you'll use constantly
- [ ] `null` and `undefined` - and how `strictNullChecks` makes them matter
- [ ] `bigint` and `symbol` - rare, but know they exist
- [ ] `any` - what it does and why it's dangerous (discussed in depth in Phase 10)
- [ ] `unknown` - the safe alternative to `any`
- [ ] `never` - a type that represents something that should never happen
- [ ] `void` - for functions that don't return a meaningful value

#### Type Annotations

- [ ] Variable annotations: `let name: string = 'Alex'`
- [ ] TypeScript's type inference - often you don't need to annotate at all
- [ ] When to annotate vs when to let inference work
- [ ] Function parameter annotations
- [ ] Return type annotations - and when to make them explicit

```ts
// TypeScript infers the type - no annotation needed
const name = 'Alex'; // inferred as string

// Annotation needed - TypeScript can't infer function parameter types
function greet(name: string): string {
  return `Hello, ${name}`;
}

// Annotation useful for clarity and contract enforcement
const getUser = (id: number): Promise<User> => fetch(`/api/users/${id}`).then(r => r.json());
```

#### Arrays and Tuples

- [ ] Array types: `string[]` or `Array<string>`
- [ ] Readonly arrays: `readonly string[]` - can't be mutated
- [ ] Tuples - fixed-length arrays with typed positions
- [ ] Labeled tuples: `[x: number, y: number]`
- [ ] Optional tuple elements

```ts
// Array
const names: string[] = ['Alice', 'Bob'];

// Tuple - position matters
const point: [number, number] = [10, 20];
const response: [status: number, body: string] = [200, 'OK'];

// Destructuring tuples
const [status, body] = response;
```

#### Objects

- [ ] Inline object types: `{ name: string; age: number }`
- [ ] Optional properties: `{ name: string; bio?: string }`
- [ ] Readonly properties: `{ readonly id: number; name: string }`
- [ ] Index signatures: `{ [key: string]: number }` - for dynamic property names

**Milestone:** Take a JavaScript utility file you've written before and add full type annotations to every function - parameters and return types. Fix everything the compiler flags.

---

### PHASE 3 - Interfaces and Type Aliases

*Duration: 1 week*
*Goal: Define reusable shapes for your data*

#### Type Aliases

- [ ] Defining a type with `type`: `type UserId = string`
- [ ] Object type aliases
- [ ] Type aliases for function types
- [ ] Type aliases for complex union and intersection types

#### Interfaces

- [ ] Defining an interface with `interface`
- [ ] Optional and readonly properties
- [ ] Methods in interfaces
- [ ] Extending interfaces: `interface AdminUser extends User`
- [ ] Implementing interfaces in classes: `class Service implements IService`
- [ ] Declaration merging - adding to an existing interface across files

#### Interface vs Type Alias - the Real Difference

- [ ] Both can describe object shapes - for this use case they're nearly identical
- [ ] `interface` supports declaration merging, `type` does not
- [ ] `type` can represent unions, intersections, primitives, tuples - `interface` cannot
- [ ] Prefer `interface` for public API shapes and object contracts
- [ ] Prefer `type` for unions, intersections, and utility transformations

```ts
interface User {
  readonly id: number;
  name: string;
  email: string;
  bio?: string;
}

interface AdminUser extends User {
  role: 'admin' | 'superadmin';
  permissions: string[];
}

// Only possible with type, not interface
type ID = string | number;
type StringOrNumber = string | number;
type Callback = (error: Error | null, result?: string) => void;
```

**Milestone:** Model a small domain - an e-commerce order system with `Product`, `CartItem`, `Order`, and `Customer` interfaces. Use `extends` at least once.

---

### PHASE 4 - Union and Intersection Types

*Duration: 1 week*
*Goal: Build flexible types that reflect real-world data*

#### Union Types

- [ ] A value that can be one of several types: `string | number`
- [ ] Union of literal types: `'left' | 'center' | 'right'`
- [ ] Union of object shapes - and why you need discriminated unions

#### Discriminated Unions

This is one of the most important patterns in TypeScript. Learn it well.

- [ ] A shared "tag" property that distinguishes union members
- [ ] TypeScript narrows the type based on the tag
- [ ] Exhaustiveness checking with `never`

```ts
type SuccessResponse = {
  status: 'success';
  data: User;
};

type ErrorResponse = {
  status: 'error';
  message: string;
  code: number;
};

type ApiResponse = SuccessResponse | ErrorResponse;

function handle(response: ApiResponse) {
  switch (response.status) {
    case 'success':
      console.log(response.data); // TypeScript knows data exists here
      break;
    case 'error':
      console.log(response.message); // TypeScript knows message exists here
      break;
    default:
      const _exhaustive: never = response; // compile error if a case is missed
  }
}
```

#### Intersection Types

- [ ] Combining multiple types into one: `TypeA & TypeB`
- [ ] All properties of both types are required
- [ ] Useful for mixins and extending shapes without inheritance

```ts
type Timestamped = {
  createdAt: Date;
  updatedAt: Date;
};

type WithId = {
  id: number;
};

type BaseEntity = WithId & Timestamped;

// Any entity type can compose this in
type Post = BaseEntity & {
  title: string;
  content: string;
};
```

**Milestone:** Model an API response type using a discriminated union with at least three states: loading, success, and error. Write a function that handles all three with exhaustiveness checking.

---

### PHASE 5 - Type Narrowing

*Duration: 1 week*
*Goal: Let TypeScript figure out which type you're working with at each point*

Type narrowing is how TypeScript tracks what type a value is inside a conditional block. It's what makes union types actually usable.

#### Built-in Narrowing

- [ ] `typeof` narrowing: `if (typeof x === 'string')`
- [ ] `instanceof` narrowing: `if (x instanceof Date)`
- [ ] Truthiness narrowing: `if (x)` narrows out `null`, `undefined`, `0`, `''`
- [ ] Equality narrowing: `if (x === 'admin')`
- [ ] `in` operator narrowing: `if ('name' in obj)`
- [ ] Assignment narrowing

#### Type Guards

- [ ] Writing a custom type guard function
- [ ] The `is` return type: `value is User`
- [ ] When to use a type guard vs a discriminated union

```ts
// Built-in narrowing
function formatId(id: string | number): string {
  if (typeof id === 'string') {
    return id.toUpperCase(); // id is string here
  }
  return id.toFixed(0); // id is number here
}

// Custom type guard
function isUser(value: unknown): value is User {
  return (
    typeof value === 'object' &&
    value !== null &&
    'id' in value &&
    'name' in value
  );
}

// Usage
const data: unknown = await fetchUser();
if (isUser(data)) {
  console.log(data.name); // safe - TypeScript knows it's a User
}
```

#### Assertion Functions

- [ ] `asserts value is Type` - a function that throws if the condition isn't met
- [ ] Useful for validating data at the boundaries of your application

**Milestone:** Write a `parseApiResponse` function that takes `unknown` and returns a typed `ApiResponse`. Use type guards to validate the shape before returning.

---

### PHASE 6 - Functions

*Duration: 1 week*
*Goal: Type every aspect of functions correctly*

- [ ] Parameter types and return types
- [ ] Optional parameters: `function fn(x: string, y?: number)`
- [ ] Default parameters: `function fn(x: string, y = 10)`
- [ ] Rest parameters: `function fn(...args: string[])`
- [ ] Function overloads - multiple signatures for the same function
- [ ] Typing `this` in a function
- [ ] Call signatures in type aliases and interfaces
- [ ] Construct signatures - typing functions used with `new`
- [ ] The difference between `() => void` and `() => never`

#### Function Overloads

```ts
// Overload signatures
function process(input: string): string;
function process(input: number): number;
function process(input: string[]): string[];

// Implementation signature - must be compatible with all overloads
function process(input: string | number | string[]): string | number | string[] {
  if (typeof input === 'string') return input.toUpperCase();
  if (typeof input === 'number') return input * 2;
  return input.map(s => s.toUpperCase());
}

process('hello');   // string
process(5);         // number
process(['a', 'b']); // string[]
```

#### Typing Higher-Order Functions

```ts
type Predicate<T> = (value: T) => boolean;
type Transform<T, U> = (value: T) => U;

function filter<T>(arr: T[], predicate: Predicate<T>): T[] {
  return arr.filter(predicate);
}

function map<T, U>(arr: T[], transform: Transform<T, U>): U[] {
  return arr.map(transform);
}
```

---

### PHASE 7 - Generics

*Duration: 2 weeks*
*Goal: Write reusable code that works across types without sacrificing safety*

Generics are the feature that separates beginner TypeScript from intermediate TypeScript. They're worth the investment.

#### The Core Concept

- [ ] A generic is a type parameter - a placeholder for a type decided later
- [ ] Syntax: `function identity<T>(value: T): T`
- [ ] TypeScript infers the type argument from the argument - no need to always specify
- [ ] When to specify explicitly: `identity<string>('hello')`

#### Generic Functions

- [ ] Single type parameter
- [ ] Multiple type parameters: `function pair<T, U>(first: T, second: U): [T, U]`
- [ ] Returning the generic type
- [ ] Generic arrow functions: `const fn = <T>(x: T): T => x`

#### Generic Interfaces and Types

- [ ] `interface Response<T> { data: T; status: number }`
- [ ] `type Nullable<T> = T | null`
- [ ] `type Pair<T, U = T> = [T, U]` - default type parameters

#### Generic Constraints

- [ ] Constraining with `extends`: `function getLength<T extends { length: number }>(value: T): number`
- [ ] Constraining to object keys: `function getProperty<T, K extends keyof T>(obj: T, key: K): T[K]`
- [ ] Conditional constraints

```ts
// Without generics - loses type information
function first(arr: any[]): any {
  return arr[0];
}

// With generics - preserves type information
function first<T>(arr: T[]): T | undefined {
  return arr[0];
}

const num = first([1, 2, 3]);      // inferred as number | undefined
const str = first(['a', 'b']);     // inferred as string | undefined

// Generic with constraint
function merge<T extends object, U extends object>(a: T, b: U): T & U {
  return { ...a, ...b };
}

// keyof constraint - only valid keys of T allowed
function getProperty<T, K extends keyof T>(obj: T, key: K): T[K] {
  return obj[key];
}

const user = { id: 1, name: 'Alex' };
getProperty(user, 'name');   // string - correct
getProperty(user, 'email');  // compile error - 'email' is not a key of user
```

#### Generic Classes

- [ ] A class that works with any type
- [ ] Generic constraints on class type parameters
- [ ] Generic methods on non-generic classes

**Milestone:** Build a generic `Result<T, E>` type that represents either a success value or an error - similar to Rust's `Result`. Implement `map`, `flatMap`, and `getOrElse` methods.

---

### PHASE 8 - Utility Types

*Duration: 1 week*
*Goal: Transform types without duplicating them*

TypeScript ships with a set of built-in utility types. These are generic types that transform other types. Learn them - they'll save you from writing a lot of boilerplate.

#### The Essential Ones

```ts
interface User {
  id: number;
  name: string;
  email: string;
  password: string;
  createdAt: Date;
}

// Make all properties optional
type PartialUser = Partial<User>;

// Make all properties required (removes optional markers)
type RequiredUser = Required<User>;

// Make all properties readonly
type ReadonlyUser = Readonly<User>;

// Pick only specific properties
type UserPreview = Pick<User, 'id' | 'name'>;

// Remove specific properties
type PublicUser = Omit<User, 'password'>;

// Extract a type from a union
type StringOrNumber = string | number | boolean;
type OnlyStrings = Extract<StringOrNumber, string>; // string

// Remove a type from a union
type WithoutBoolean = Exclude<StringOrNumber, boolean>; // string | number

// Get the return type of a function
function getUser() { return { id: 1, name: 'Alex' }; }
type UserReturn = ReturnType<typeof getUser>; // { id: number; name: string }

// Get the parameters of a function as a tuple
type GetUserParams = Parameters<typeof getUser>; // []

// Get the type a Promise resolves to
type ResolvedUser = Awaited<Promise<User>>; // User

// Construct an object type from a union of keys
type Flags = Record<'read' | 'write' | 'delete', boolean>;
// { read: boolean; write: boolean; delete: boolean }

// Make properties nullable
type Nullable<T> = { [K in keyof T]: T[K] | null };
```

#### NonNullable, Required - Common Patterns

- [ ] `NonNullable<T>` - removes `null` and `undefined` from a type
- [ ] `Required<T>` - makes all optional properties required
- [ ] Composing utility types: `Readonly<Pick<User, 'id' | 'name'>>`

**Milestone:** Given a large interface with 10+ properties, build 5 derived types using utility types only - no copy-pasting property definitions.

---

### PHASE 9 - Classes in TypeScript

*Duration: 1 week*
*Goal: Use TypeScript's class features for well-structured object-oriented code*

- [ ] Class properties with type annotations
- [ ] Access modifiers: `public`, `private`, `protected`
- [ ] Readonly properties
- [ ] Private class fields with `#` vs TypeScript's `private` keyword - and the difference
- [ ] Parameter properties: `constructor(private name: string)` shorthand
- [ ] Abstract classes and abstract methods
- [ ] Implementing interfaces with `implements`
- [ ] Static properties and methods
- [ ] Typing `this` in class methods
- [ ] Generic classes

```ts
abstract class Repository<T extends { id: number }> {
  protected items: T[] = [];

  findById(id: number): T | undefined {
    return this.items.find(item => item.id === id);
  }

  findAll(): T[] {
    return [...this.items];
  }

  abstract save(item: T): void;
  abstract delete(id: number): void;
}

class UserRepository extends Repository<User> {
  save(user: User): void {
    const index = this.items.findIndex(u => u.id === user.id);
    if (index >= 0) {
      this.items[index] = user;
    } else {
      this.items.push(user);
    }
  }

  delete(id: number): void {
    this.items = this.items.filter(u => u.id !== id);
  }
}
```

#### `private` vs `#`

```ts
class Counter {
  private count = 0;   // TypeScript-only - not truly private at runtime
  #secret = 'hidden';  // JavaScript private field - actually private at runtime

  increment() { this.count++; }
}

const c = new Counter();
(c as any).count; // accessible at runtime - TypeScript's private doesn't protect this
// c.#secret; - syntax error even in JS - truly inaccessible
```

---

### PHASE 10 - `any`, `unknown`, and Escape Hatches

*Duration: 3-5 days*
*Goal: Know when TypeScript's safety can be bypassed - and when not to*

#### `any` - What It Actually Does

- [ ] `any` turns off all type checking for that value and everything derived from it
- [ ] It's contagious - an `any` value can infect the types around it
- [ ] When TypeScript infers `any`: implicit `any` from unannotated parameters (blocked by `strict`)
- [ ] `noImplicitAny` in `tsconfig` - error on implicit any, always enable
- [ ] Legitimate uses of `any`: very rarely, in migration from JS, or for complex dynamic types not worth solving

#### `unknown` - the Safe Alternative

- [ ] `unknown` is like `any` - it can hold any value
- [ ] Unlike `any`, you must narrow it before using it
- [ ] Use `unknown` for: API responses, `catch` block errors, user input, `JSON.parse` results

```ts
// Dangerous - no checking at all
function processAny(value: any) {
  value.toUpperCase(); // no error, but crashes at runtime if value is a number
}

// Safe - must narrow first
function processUnknown(value: unknown) {
  if (typeof value === 'string') {
    value.toUpperCase(); // fine - narrowed to string
  }
  // value.toUpperCase() here would be a compile error
}

// Typing catch blocks - error is unknown in modern TypeScript
try {
  doSomething();
} catch (error) {
  if (error instanceof Error) {
    console.error(error.message); // safe
  }
}
```

#### Type Assertions

- [ ] `as` syntax: `value as string`
- [ ] Non-null assertion: `value!` - tells TypeScript the value is not null/undefined
- [ ] `as unknown as T` - the double assertion escape hatch
- [ ] When assertions are legitimate vs when they're suppressing real bugs

```ts
// Legitimate assertion - you know more than TypeScript
const canvas = document.getElementById('canvas') as HTMLCanvasElement;

// Non-null assertion - you're sure the element exists
const form = document.querySelector('#signup-form')!;

// Dangerous assertion - suppressing a real type error
const user = (getUser() as unknown) as AdminUser; // lying to the compiler
```

#### Type Casting in Practice

- [ ] `satisfies` operator - validate a value matches a type without widening it
- [ ] `const` assertions: `as const` - infer the narrowest possible type

```ts
// as const - narrows literal types
const config = {
  endpoint: '/api/users',
  method: 'GET',
} as const;
// config.method is 'GET', not string

// satisfies - validate shape without losing inference
const palette = {
  red: [255, 0, 0],
  green: '#00ff00',
} satisfies Record<string, string | number[]>;

palette.red;   // still inferred as number[], not string | number[]
palette.green; // still inferred as string
```

---

### PHASE 11 - Advanced Types

*Duration: 2 weeks*
*Goal: Understand the type system well enough to work with complex real-world code*

#### Mapped Types

Transforming every property of a type according to a rule.

- [ ] Basic mapped type syntax: `{ [K in keyof T]: ... }`
- [ ] Adding/removing `readonly` and `?` modifiers
- [ ] Remapping keys with `as`

```ts
// Make all properties optional (reimplementing Partial)
type MyPartial<T> = {
  [K in keyof T]?: T[K];
};

// Make all properties nullable
type Nullable<T> = {
  [K in keyof T]: T[K] | null;
};

// Convert all properties to getters
type Getters<T> = {
  [K in keyof T as `get${Capitalize<string & K>}`]: () => T[K];
};
// Getters<{ name: string }> → { getName: () => string }
```

#### Conditional Types

Types that branch based on a condition.

- [ ] Syntax: `T extends U ? X : Y`
- [ ] Conditional types with type parameters
- [ ] `infer` keyword - extract a type from within another type
- [ ] Distributive conditional types - how they work over unions

```ts
// Extract the return type (reimplementing ReturnType)
type MyReturnType<T> = T extends (...args: any[]) => infer R ? R : never;

// Extract the element type from an array
type ElementType<T> = T extends (infer E)[] ? E : never;
// ElementType<string[]> → string
// ElementType<number[]> → number

// Flatten one level of array nesting
type Flatten<T> = T extends Array<infer Item> ? Item : T;
```

#### Template Literal Types

- [ ] Building string types from other string types
- [ ] Combining with `keyof` and mapped types for powerful patterns
- [ ] `Uppercase`, `Lowercase`, `Capitalize`, `Uncapitalize` built-ins

```ts
type EventName = 'click' | 'focus' | 'blur';
type HandlerName = `on${Capitalize<EventName>}`;
// 'onClick' | 'onFocus' | 'onBlur'

type CSSProperty = 'margin' | 'padding';
type CSSDirection = 'top' | 'right' | 'bottom' | 'left';
type CSSSpacing = `${CSSProperty}-${CSSDirection}`;
// 'margin-top' | 'margin-right' | ... | 'padding-left'
```

#### `keyof` and `typeof`

- [ ] `keyof T` - union of all keys of type `T`
- [ ] `typeof value` - get the type of a JavaScript value
- [ ] Combining: `keyof typeof obj` - union of keys from an existing object

```ts
const routes = {
  home: '/',
  about: '/about',
  contact: '/contact',
} as const;

type Route = typeof routes[keyof typeof routes];
// '/' | '/about' | '/contact'

type RouteName = keyof typeof routes;
// 'home' | 'about' | 'contact'
```

**Milestone:** Implement your own versions of `Partial`, `Required`, `Readonly`, `Pick`, `Omit`, and `ReturnType` using mapped types and conditional types. Don't look at the TypeScript source - figure out the implementation yourself.

---

### PHASE 12 - Modules and Declaration Files

*Duration: 1 week*
*Goal: Work with typed modules and untyped third-party libraries*

#### TypeScript Modules

- [ ] TypeScript treats each file with `import`/`export` as a module
- [ ] Files without `import`/`export` are scripts - they share the global scope
- [ ] Re-exporting: `export { User } from './user'`
- [ ] Namespace imports: `import * as utils from './utils'`
- [ ] Type-only imports: `import type { User } from './user'` - erased at compile time, safe for circular imports

#### Declaration Files

- [ ] What `.d.ts` files are - type information without implementation
- [ ] `@types/*` packages - community type definitions for untyped libraries
- [ ] Writing your own declaration file for an untyped JS module
- [ ] Module augmentation - adding types to an existing module

```ts
// Declaring a module that has no types
declare module 'untyped-library' {
  export function doThing(value: string): number;
  export const VERSION: string;
}

// Augmenting an existing module
declare module 'express' {
  interface Request {
    user?: User; // add a custom property to Express's Request type
  }
}
```

#### `paths` and `baseUrl` in tsconfig

- [ ] Setting up path aliases: `@/components` instead of `../../../components`
- [ ] Why your bundler (Vite, webpack) also needs to know about these aliases

```json
{
  "compilerOptions": {
    "baseUrl": ".",
    "paths": {
      "@/*": ["src/*"],
      "@components/*": ["src/components/*"]
    }
  }
}
```

---

### PHASE 13 - Decorators

*Duration: 1 week*
*Goal: Understand the decorator pattern and TypeScript's implementation*

Decorators are still a Stage 3 proposal in JavaScript (as of 2026), but TypeScript has supported an experimental version for years and the new standard version is available in TypeScript 5.0+.

#### What Decorators Are

- [ ] A decorator is a function that modifies a class, method, property, or parameter
- [ ] Decorators use `@` syntax and are applied at declaration time
- [ ] They're a form of metaprogramming - code that describes how other code should behave

#### TypeScript 5.0+ Decorators (Standard)

- [ ] Class decorators
- [ ] Method decorators
- [ ] Accessor decorators
- [ ] Field decorators
- [ ] `accessor` keyword

```ts
// A class decorator that adds logging
function logged<T extends { new(...args: any[]): {} }>(Base: T) {
  return class extends Base {
    constructor(...args: any[]) {
      console.log(`Creating instance of ${Base.name}`);
      super(...args);
    }
  };
}

@logged
class UserService {
  constructor(private readonly db: Database) {}
}

// A method decorator that measures execution time
function measure(
  target: any,
  context: ClassMethodDecoratorContext
) {
  return function (this: any, ...args: any[]) {
    const start = performance.now();
    const result = target.call(this, ...args);
    const end = performance.now();
    console.log(`${String(context.name)}: ${end - start}ms`);
    return result;
  };
}

class ReportService {
  @measure
  generateReport(data: ReportData): Report {
    // expensive operation
  }
}
```

#### When to Use Decorators

Decorators are common in frameworks like NestJS, Angular, and TypeORM. If you're not using these frameworks, you'll rarely write decorators yourself - but you'll encounter them and need to understand what they do.

---

### PHASE 14 - TypeScript with React

*Duration: 1 week*
*Goal: Type React components, hooks, and events correctly*

This phase assumes you know React. It focuses only on TypeScript-specific patterns.

#### Typing Components

- [ ] Typing props with an interface
- [ ] `children` prop: `React.ReactNode` for anything renderable
- [ ] Optional props with defaults
- [ ] `React.FC` - and why many teams avoid it (it implicitly adds `children`, which is often not wanted)
- [ ] Prefer plain function signatures with explicit prop types

```tsx
interface ButtonProps {
  label: string;
  onClick: () => void;
  variant?: 'primary' | 'secondary' | 'danger';
  disabled?: boolean;
  children?: React.ReactNode;
}

// Preferred: explicit function, no React.FC
function Button({ label, onClick, variant = 'primary', disabled = false }: ButtonProps) {
  return (
    <button className={`btn-${variant}`} onClick={onClick} disabled={disabled}>
      {label}
    </button>
  );
}
```

#### Typing Events

```tsx
// Input change event
function handleChange(e: React.ChangeEvent<HTMLInputElement>) {
  setValue(e.target.value);
}

// Form submit event
function handleSubmit(e: React.FormEvent<HTMLFormElement>) {
  e.preventDefault();
}

// Button click
function handleClick(e: React.MouseEvent<HTMLButtonElement>) {
  e.stopPropagation();
}

// Keyboard event
function handleKeyDown(e: React.KeyboardEvent<HTMLInputElement>) {
  if (e.key === 'Enter') submit();
}
```

#### Typing Hooks

```tsx
// useState with type parameter when inference isn't enough
const [user, setUser] = useState<User | null>(null);

// useRef for DOM elements
const inputRef = useRef<HTMLInputElement>(null);

// useRef for mutable values (not null, no DOM)
const timerRef = useRef<ReturnType<typeof setTimeout>>(undefined);

// useReducer with typed state and action
type Action =
  | { type: 'increment' }
  | { type: 'decrement' }
  | { type: 'reset'; payload: number };

function reducer(state: number, action: Action): number {
  switch (action.type) {
    case 'increment': return state + 1;
    case 'decrement': return state - 1;
    case 'reset': return action.payload;
  }
}
```

#### Typing Context

```tsx
interface ThemeContextValue {
  theme: 'light' | 'dark';
  setTheme: (theme: 'light' | 'dark') => void;
}

// Avoid providing a misleading default - throw if used outside the provider
const ThemeContext = createContext<ThemeContextValue | null>(null);

function useTheme(): ThemeContextValue {
  const context = useContext(ThemeContext);
  if (!context) throw new Error('useTheme must be used within ThemeProvider');
  return context;
}
```

#### ComponentProps and HTMLAttributes

```tsx
// Get the props type of any component
type ButtonProps = React.ComponentProps<typeof Button>;

// Extend HTML element props
interface InputProps extends React.InputHTMLAttributes<HTMLInputElement> {
  label: string;
  error?: string;
}
```

**Milestone:** Take a React component you built before and convert it fully to TypeScript. Type every prop, every event handler, every hook. No `any`.

---

### PHASE 15 - Real-World Patterns and Best Practices

*Duration: 1-2 weeks*
*Goal: Apply TypeScript the way professional codebases do*

#### Typing API Responses

```ts
// Define your API contract as types
interface ApiSuccess<T> {
  data: T;
  status: 'success';
}

interface ApiError {
  message: string;
  code: string;
  status: 'error';
}

type ApiResponse<T> = ApiSuccess<T> | ApiError;

// Validate at runtime - TypeScript can't check this at runtime
async function fetchUser(id: number): Promise<ApiResponse<User>> {
  const res = await fetch(`/api/users/${id}`);
  const json = await res.json();
  // At this boundary, validate with Zod or a type guard
  return json;
}
```

#### Zod - Runtime Validation + Type Inference

```ts
import { z } from 'zod';

const UserSchema = z.object({
  id: z.number(),
  name: z.string().min(1),
  email: z.string().email(),
  role: z.enum(['user', 'admin']),
  createdAt: z.string().datetime(),
});

// Infer TypeScript type from the schema - single source of truth
type User = z.infer<typeof UserSchema>;

async function fetchUser(id: number): Promise<User> {
  const data = await fetch(`/api/users/${id}`).then(r => r.json());
  return UserSchema.parse(data); // throws if the response doesn't match
}
```

#### Organizing Types

- [ ] Co-locate types with the code that uses them - not in a single `types.ts` file
- [ ] Export types from the module that owns them
- [ ] `types.ts` at module level is fine; a global `types.ts` for everything is a code smell
- [ ] Use barrel files (`index.ts`) for clean public APIs from a directory

#### Strictness Configuration

```json
{
  "compilerOptions": {
    "strict": true,
    "noUncheckedIndexedAccess": true,
    "noImplicitReturns": true,
    "noFallthroughCasesInSwitch": true,
    "exactOptionalPropertyTypes": true
  }
}
```

Each of these catches real bugs. Enable them from the start of a new project.

---

## Common Mistakes

**1. Using `any` to silence compiler errors**
Every `any` you add is a bet that TypeScript's error was wrong. It's usually right. Understand why it's complaining before silencing it.

**2. Typing everything explicitly when inference works**
TypeScript infers types from values. `const name = 'Alex'` doesn't need `: string`. Add annotations where inference can't work - function parameters, ambiguous initializations.

**3. Using `interface` for everything, including unions**
Interfaces can't represent `type Status = 'active' | 'inactive'`. Use `type` for unions, primitive aliases, and utility transformations. Use `interface` for object shapes intended to be extended.

**4. Asserting instead of narrowing**
`value as string` is a promise to the compiler. Type narrowing (`if (typeof value === 'string')`) is proof. Use narrowing wherever possible. Use assertions only when you genuinely have information the compiler doesn't.

**5. Typing API responses as a specific type without validation**
TypeScript types are erased at runtime. An API can return anything. Use Zod (or similar) to validate and parse external data at the boundary of your application.

**6. Ignoring `strictNullChecks`**
Running TypeScript without `strict: true` or with `strictNullChecks: false` is writing JavaScript with extra steps. Null and undefined are the source of most runtime crashes. Strict null checks are the most valuable part of TypeScript.

**7. Fighting the compiler instead of understanding it**
When TypeScript gives you an error you don't understand, the answer is almost never to add `as any` or `!`. Read the error, understand what it's saying, and fix the actual issue. The compiler is usually right.

**8. Not using `as const`**
Without `as const`, TypeScript widens object and array literals. `{ method: 'GET' }` infers `method` as `string`. `{ method: 'GET' } as const` infers it as `'GET'`. This matters for discriminated unions and API call objects.

---

## What Comes After This Roadmap

| Area | What to Learn |
|---|---|
| **Advanced type-level programming** | Conditional types, recursive types, type-level algorithms |
| **Performance** | Avoiding slow types, `isolatedModules`, project references |
| **Full-stack TypeScript** | tRPC - end-to-end type safety between server and client |
| **Schema validation** | Zod, Valibot, ArkType - runtime type safety |
| **Declaration file authoring** | Writing `.d.ts` for open-source libraries |

---

## Free Resources

**Official**

- [TypeScript Handbook](https://www.typescriptlang.org/docs/handbook/intro.html) - the official guide. Start here.
- [TypeScript Playground](https://www.typescriptlang.org/play) - experiment in the browser, no setup needed.
- [TypeScript Release Notes](https://www.typescriptlang.org/docs/handbook/release-notes/overview.html) - every version's new features.

**Books (free online)**

- [Total TypeScript Essentials](https://www.totaltypescript.com/books/total-typescript-essentials) - the clearest beginner-to-intermediate TypeScript book.
- [Tackling TypeScript - Dr. Axel Rauschmayer](https://exploringjs.com/tackling-ts) - thorough and well-written.
- [TypeScript Deep Dive](https://basarat.gitbook.io/typescript) - comprehensive reference.

**Practice**

- [type-challenges](https://github.com/type-challenges/type-challenges) - progressively harder type-level challenges. Highly recommended.
- [TypeScript Exercises](https://typescript-exercises.github.io) - interactive exercises in the browser.
- [ReadyToDev.Pro - TypeScript Roadmap](https://readytodev.pro/roadmaps/typescript) - this roadmap with progress tracking.

**Videos**

- [Matt Pocock - YouTube](https://www.youtube.com/@MattPocockUk) - short, focused TypeScript tips.
- [Jack Herrington - No BS TypeScript (YouTube)](https://www.youtube.com/playlist?list=PLNqp92_EXZBJYFrpEzdO2EapvU0GOJ09n) - free video series.

---

## Related Roadmaps

- [JavaScript Roadmap](https://github.com/readytodev-pro/javascript-roadmap) - prerequisite: solid JavaScript before TypeScript
- [React Developer Roadmap](https://github.com/readytodev-pro/react-developer-roadmap) - using TypeScript with React
- [Frontend Developer Roadmap](https://github.com/readytodev-pro/frontend-developer-roadmap) - the full picture
- [Frontend Interview Questions](https://github.com/readytodev-pro/frontend-interview-questions) - TypeScript questions with answers

---

## Contributing

Found an error or a pattern worth adding? Contributions are welcome.

See [CONTRIBUTING.md](./CONTRIBUTING.md) for guidelines. Issues labeled `good first issue` are a good starting point.

---

## Did This Help You?

If this roadmap saved you time - star the repository. It helps other developers find it.

### [readytodev.pro/roadmaps/typescript](https://readytodev.pro/roadmaps/typescript)

---

**TypeScript doesn't slow you down. Confusion about TypeScript does. Push through the early friction - it pays off.**

*Made with care by [ReadyToDev.Pro](https://readytodev.pro)*
