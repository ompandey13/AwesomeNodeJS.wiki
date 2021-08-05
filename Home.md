# Code Reviews

This template documents how to review code. Helpful for new and remote employees to get and stay aligned.

# Philosophy

Why do you perform code reviews? What are your guiding principles for these reviews?

- Consistent design and implementation
- Minimising your mistakes and their impact
- Ensuring project quality and meeting requirements
- Improving code performance
- Sharing new techniques

# Preparing Code for Review

Preparation sets your reviewers up for success.

### Commit Messages

Make sure your commit messages are descriptive. 

### Github PR Descriptions

Your PR descriptions should be an extension of your commit messages. Write about both what the commit changes, and how you implemented the change. 

# Performing Code Reviews

### How to Review

- Make two passes over the PR if it's substantial.
    - On the first pass, come to an understanding of the code change at a high level.
    - On the second pass, pay more attention to semantic details.
    - On third pass, check performance related things.

# Examples

```jsx
var commentCount = 0;
```

You might suggest that this be a `let` instead of `var`. 

# Semantic details need to pay attention

### Strict configuration

Strict configuration should be mandatory and enabled by default, as there is not much value using Typescript without these settings. Without it, programs are slightly easier to write but you also lose many benefits of static type checking. The flags that need to be enabled in tsconfig.json are:

```json
{
    "forceConsitentCasingInFileNames": true,
    "noImplicitReturns": true,
    "strict": true,
    "noUnusedLocals": true
}
```

### General types - prefer to use primitive types

Use the primitive type number, string, boolean instead of String, Boolean, Number. These types refer to non-primitive boxed objects which are never appropriately used in Javascript.

### Type inference

Instead of explicitly declaring the type, let the compiler automatically infer the type for you. Because it knows better which type it is:

```jsx
let name = 'David';  //name is string
let age = 11; // age is number
```

### Callback types

By callback which returns value, can be ignored. Other case using void instead of any is prefered:

```jsx
function cal(x: () => any) {
    var y = x();
    y.doAnything();  // ok but unchecked
}
```

Using void is safer because it prevents using any value, which could be unchecked:

```jsx
function cal(x: () => void) {
    var y = x();
    y.doAnything(); // Error
}
```

### Function parameters

By function with a lot of parameters or parameters with the same type. It makes sense to change the function to take parameter as an object instead

```jsx
function cal(x: string, y: string, z: string) {}
```

By such a function, it’s quite easy to call it with the wrong order of parameters. For instance: cal(x, z, y) Change the function to take an object:

```jsx
function cal(foo: {x: string, y: string, z: string}) {}
```

The function call will look like: cal({x, y, z}) which makes it easier to spot mistakes and review code.

### Overloads - Ordering

The more specific overloads should be put after the more general overloads. Example:

```jsx
interface Person {}
interface Worker extends Person {}
function tun (w: Worker) : number;
function tun (p: Person) : string;
function tun (a: any) : any;
var w: Worker;
var y = tun (w); // y: any
```

Should define the following order:

```jsx
declare function tun (a: any) : any;
declare function tun (p: Person) : string;
declare function tun (w: Worker) : number;
var w: Worker;
var y = tun (w); // y: number
```

Because the first matching overload will be resolved. When the more general one is declared, the less general one will be hidden.

Overload - use optional parameter

In the following example, you can use optional parameter(s) for only one declared function

```jsx
interface Business {
  cal (x: string) : number;
  cal (x: string, y: string) : number;
  cal (x: string, y: string, z: number) : number;
}
interface Business {
  cal (x: string, y?: string, z?: number) : number;
}
```

But it only works for functions which have the same return type.

Overload - use union type

```jsx
interface Business {
   cal () : string;
   cal (x: string) : number;
   cal (x: number) : number;
}
```

Instead you might use union type like this:

```jsx
interface Business {
   cal () : string;
   cal (x: string | number) : number;
}
```

### Don’t use "bind"

"bind" returns any. If you take a look into the definition of bind:

```jsx
bind (thisArg: any, ...anyArray: any[]) : any
```

This means that by using bind it’ll always return "any" and for bind() there is no type check, it accepts any type:

```jsx
function add (x: number, y: number) {
   return x + y;
}
let curryAdd = add.bind(null, 111);
curryAdd(333); // Ok but no type checked
curryAdd('333') // Allowed because no type check
```

Better to write it with arrow function:

```jsx
let curryAdd = (x: number) => add(111, x);
curryAdd(333) // Ok and type check
curryAdd('333') // Error
```

So that with the static type check, the compiler discovers the wrong type and does not silently allow for any type by binding. But in the new version of Typescript there will be more strictly-typed for "bind" on function types.

### Non existing value - prefer to use undefined as null

When a value on an object property or a function parameter is missing, you can use Typescript optional "?" to say so.

```jsx
interface Worker {
   name: string;
   address?: string;
}
```

### Interface vs types

If you are working with objects or classes use an interface and if you are not using object or classes then use the type and be consistent with your codebase.

### Naming convention

**camelCase** is the near-universal convention for plain non-class functions and variables in JavaScript. PascalCase is generally used for class constructors and namespaces.

### Typescript Generics

Try to figure out if the code is properly using generics and meet the following.

- Provide better readability of your code
- Provide a type-safe variable for unknowns, such as retrieving API data sets or accepting user input
- Help you catch unsuspected scenarios with unknown variables
- Let your IDE give you better IntelliSense suggestions
- Assist TypeScript to properly consume otherwise non-type-safe data (API responses, user input, calculations, parsing a JSON file, etc.)
- Keep you from assigning the ‘any type’ to unknown variables
- Properly type your variable will also serve a pseudo documentation purpose, whereas you read the code and understand what the variables are used for

### any

❌ Don’t use any as a type unless you are in the process of migrating a JavaScript project to TypeScript.

### Use Utility Types

Aside from opaque types, also learn and use other utility types — they will help make your code much easier to understand.

TypeScript already has a few utility types built-in, such as `Partial<T>`, which makes all properties of `T` optional, or `Readonly<T>`, which makes `T` read-only. (There are also [npm](https://www.npmjs.com/) packages of additional third-party utility types available.)

When you start using them, you will soon notice that you will have fewer redundant/duplicate TypeScript types, and more narrowly defined types in your code.

### Use Prettier

In any codebase that multiple people work on, or that the same person works on over longer periods of time, the coding style will be inconsistent.

Even if you agree on the age-old battle of “tabs vs. spaces”, some may indent multi-line function calls differently, while others write JSON objects differently and so on.

### Use ESLint and SonarJS

Similar to how Prettier is essential to the formatting of your coding, every project should use ESLint for their coding standards, along with the ESLint plugin SonarJS.

ESLint has, in the recommended setting, many rules that will improve the quality of your code, and help you avoid common mistakes.

Even for advanced programmers it’s helpful to be reminded that a getter has no return value, or a variable is undeclared in the current scope; we all make mistakes.

In addition to ESLint’s features, SonarJS adds some complexity checks to your code, which are helpful to just code away and then break your methods into smaller pieces.

This is also a great help when refactoring or adding new requirements to existing features and not accidentally ending up with over-complex functions.

# DB Queries

Best practices for structuring queries

![Code%20Reviews%205cd00a3cf6404031b15b8adeb922bb16/Untitled.png](Code%20Reviews%205cd00a3cf6404031b15b8adeb922bb16/Untitled.png)

Using indexes can sometimes be counterproductive. For example, if your tables are frequently hit by `INSERT`, `UPDATE`, or `DELETE` statements, then your overall performance could drop because indexes must be modified after those operations.

When you need to perform a single, large batch insert, temporarily dropping your indexes can accelerate the process

### **Steer clear of correlated subqueries and coding loops**

Correlated subqueries depend on values from a parent query. Newer developers love using them because subqueries make coding more convenient. Unfortunately, structuring queries in this fashion can drag down performance. Take the following example:

```sql
SELECT c.Name,
c.Age
(SELECT StudentName FROM Student WHERE ID = c.StudentID) AS StudentName
FROM Teacher c
```

In the above code, the inner query is being run for every row processed by the outer query, which is unnecessary. You could restructure this example using a join:

```sql
SELECT c.Name,
c.Age,
co.StudentName
FROM Teacher c
LEFT JOIN Student co
ON c.StudentID = co.StudentID
```

Likewise, you should do everything you can to **avoid coding loops at all costs**.

### **More quick tips for boosting database performance**

Here is a list of quick alterations you can make to see some small yet instantaneous improvements:

1. Create a primary key as a clustered index for every table. Fortunately, Enterprise Manager clusters primary keys by default. You should also set up an index for any column that is a foreign key.
2. Unless you're writing banking software, then don't bother with locking. Using `SET TRANSACTION ISOLATION LEVEL READ UNCOMMITTED` at the top and reverting to `READ COMMITTED` at the bottom of your storage procedures is more effective than using the `NOLOCK` hint.
3. Feel free to use transactions when needed, but don't allow any user interaction while they are in progress. It's best to keep all of your transactions inside a stored procedure.
4. Don't use temp tables unless you absolutely need them.
5. Scan your code for uses of the `NOT IN` command and replace them with a left outer join.
6. Speaking of which, make it a habit to review your code before and after each change you make.
7. Find ways to lower the amount of required round trips to the server. For example, try returning multiple `RESULT SETS`.
8. Instead of using `SELECT *` statements, you should just individually specify each column you require even if you need every column in a table.
9. When checking to see if a record exists, use `EXISTS()` instead of `COUNT()`. They are both effective, but `EXISTS()` stops running automatically once it finds the requested record, which will result in better performance and cleaner code.