# JSDoc Documentation

![JSDoc Logo](Resources/images/Code Documentation Tool/JSDoc_Logo.jpg)

## 1. Introduction

Documentation is an essential component in software development, particularly for React
Native apps where components, functions, and hooks interact across multiple screens. JSDoc
is a widely-used tool for generating documentation directly from JavaScript or TypeScript
source code.

By using JSDoc, we can maintain clear, structured, and up-to-date documentation that helps:

* Onboard new developers quickly
* Maintain consistency across codebase
* Generate interactive documentation for APIs and modules

## 2. What is JSDoc

JSDoc is an API documentation generator for JavaScript, similar to Javadoc or phpDocumentor
that parses specially formatted comments in code to produce structured documentation in
HTML or Markdown.

It supports:

* Functions, methods, and parameters
* Classes and inheritance
* Modules and namespaces
* Custom types using `@typedef`

Example:

```JavaScript
/**
 * Represents a book.
 * @constructor
 * @param {string} title - The title of the book.
 * @param {string} author - The author of the book.
 */
function Book(title, author) {
}
```

![Example Output](Resources/images/Code Documentation Tool/JSDoc_example.jpg)

## 3. Installation

### Step 1: Initialize Project and Install JSDoc

First, initialize a Node.js project and install JSDoc as a development dependency:

```bash
npm init -y
npm i -D jsdoc
```

#### Key Points

* `npm` – Node Package Manager, used to install and manage JavaScript packages.
* `i` – Short for `install`. It tells npm to install a package.
* `-D` – Short for `--save-dev`. It indicates that the package is a development dependency.
  * Development dependencies are tools needed only during development (like JSDoc, linters, testing frameworks) and are **not required in production**.
  * They are stored under `"devDependencies"` in `package.json`.

### Step 2: Configure JSDoc

Create a `jsdoc.json` configuration file in the project root. This file defines which files to include, plugins to use, template options, and the destination folder for the generated documentation.
Example `jsdoc.json`:

```JSON
{
    "source": {
        "include": ["src"],
        "includePattern": ".js$",
        "excludePattern": "(node_modules/|docs)"
    },
    "plugins": ["plugins/markdown"],
    "templates": {
        "cleverLinks": true,
        "monospaceLinks": true
    },
    "opts": {
        "recurse": true,
        "destination": "./docs/"
    }
}
```
