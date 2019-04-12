# Code Quality agreements
This page explains the choices and agreements we made about the code quality within the app.

## Choices and Agreements
Considering everyones prefrence when coding, we have decided upon the follwing things

### General agreements
  * We use single quotes `' '`
  * We indent using `tabs`

### When coding in JavaScript:

Since we want to learn the newest things posible we will write using the ECMASCRIPT specification ES6 and up. Everyone already started developing using the ES6 specification so we agreed to this:
  * We will use `let` and `const`. `var` is not allowed.
  * We will use `Promises` and `async/await` to handle asynchronity

## JavaScript linter
To adhere to our set code standard, we use linters.
There are serveral linters out there. We decided for  Eslint for our project. We were already familiar with this linter.

Linting tools like ESLint allow developers to discover problems with their JavaScript code without executing it. The primary reason ESLint was created was to allow developers to create their own linting rules. ESLint is designed to have all rules completely pluggable. You can easy install Eslint via npm packages.

Besides our familiarty with the tool ESlint is unopinionated. Which means it discovers problems with our code, but not demand a certain code standard. The code standard we decided can be added using extends, which we did.

The startup scripts of the app uses eslint to check our standards before the app runs.
