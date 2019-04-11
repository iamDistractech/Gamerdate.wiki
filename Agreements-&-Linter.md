# Linter & Agreements 

## Linter:

We choose Eslint for our project. We were already familiar with this linter and there were good reviews about it.

Linting tools like ESLint allow developers to discover problems with their JavaScript code without executing it. The primary reason ESLint was created was to allow developers to create their own linting rules. ESLint is designed to have all rules completely pluggable. You can easy install Eslint via npm packages.

### What is good about Eslint:

* Rule API is used both by bundled and custom rules.

* Additional rules and formatters can be specified at runtime.

* Rules and formatters don't have to be bundled to be used

* Every rule can be turned off or on.

* Every rule can be set to a warning or error individually

* ESLint does not promote any particular coding style

* Any bundled rules are generalizable

# Agreements
## General
* English is the coding and documenting language
* Commits are also in english

## Branches
### Master branch
* The master branch is used for deployment
* The master branch is protected

### Devlopment branch
* The development branch is the base branch
* The development branch is used for staging
* The development branch is protected
* Open a pull request to merge a feature or fix to this branch(see also Pull Requests)

### Feature branches
* These are used to create a new feature
* Use the name of the feature to as the branch name with `feature-` prefix
* Once a feature is finished the branch should be deleted

## Pull requests
* When a feature is ready or a milestone has been reached, a pull request can be made
* The pull request is from a branch into the development branch
* At least 2 code reviewers are required before merging can be completed

## Commits
* We use the prefix `add` if something new is added to the branch
* We use the prefix `fix` for fixes
* After the prefix `add` or `fix` there is a short(~10 words)descriptive message about the commit


## Code Agreements
```
 "rules": {
      "indent": [
        "error",
        "tab"
      ],
      "linebreak-style": [
        "error",
        "unix"
      ],
      "quotes": [
        "error",
        "single"
      ],
      "semi": [
        "error",
        "always"
      ],
      "no-var": "error"
    }
  },
```