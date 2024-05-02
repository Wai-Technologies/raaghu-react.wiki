# Auto formatting

We use [Prettier](https://prettier.io/) to keep our code style consistent. You do not have to worry about formatting your source code as Prettier will take care of it for you. We ensure the code stays consistent by running Prettier as a pre-commit hook.

> If you use VS Code, you can use [this plugin](https://marketplace.visualstudio.com/items?itemName=esbenp.prettier-vscode) to help you run the formatter on save. Be sure to set **"prettier.requireConfig": true** in your user settings to only use Prettier in projects with a prettier config (to prevent its default settings from being applied to all code).

Prettier handles elements of formatting including:

- Single quotes (usually). Exceptions which use double quotes:
  - JSX attributes
  - Strings with single quotes inside
- 2 spaces for indentation
- Semicolons
- Curly braces around conditionals and loops
- Open curly braces don't go on a separate line

# Other guidelines

**Use camelCase when naming objects, functions, and instances.**

This applies regardless of whether the function is internal or exported.

**Good**

````bias
const thisIsMyObject = {};
function thisIsMyFunction() {}
````
For utility files exporting a single function, the filename should be identical to the function's name (casing and all).

**Use PascalCase for classes / components / interfaces**

**Good**
````bias
class User {
  constructor(options) {
    this.name = options.name;
  }
}

// React component
const MyComponent = props => <div>{props.name}</div>;

interface ISampleInterface {
  name: string;
}
````
**Bad**

class user {
  constructor(options) {
    this.name = options.name;
  }
}

// React component
const myComponent = props => <div>{props.name}</div>;

interface sampleInterface {
  name: string;
}
Use prefixed underscores to identify private consts, methods, and functions
const _privateConst = 1;

class Foo {
  private _member = 1;
}

function _privateFunction() {
  // ...
}
````

**Interface prefixing**

Historically we've prefixed all interface names (and sometimes type names) with I, for example IPerson. In newer code, we're dropping this prefix.

Until all code is updated, please follow the convention for the package you're working in. This is enforced by lint rules.

**Avoid including the words Core, Utility, Common, or Helper in names**

These words are generic and don't convey any meaning; use more descriptive words.