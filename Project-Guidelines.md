# Project Guidelines

## General
* Variable names and functions : camelCase -> `thisIsAVariable`
* English comments 


## Python
* Nom de variable et fonctions publiques : PascalCase -> `ThisIsAPublicVariable`
* Nom de classes, record et struct : PascalCase -> `ThisIsAClassName`
* Only one class per module (`.py` file)


## Javascript
* Only use the yarn package manager


## Git

### GitFlow
* Branch `main` : Branch for posting official versions of the application
* Branch `develop` : Branch for developing new features, making changes and fixing bugs
* All commits are made in the `develop` branch. Only use merge for the `main` branch

### Commit

`{type}({scope}): {subject}`

**Type - {type}**

* feat -> feature
* fix -> bug fix
* docs -> documentation
* style -> formatting, lint stuff
* init -> initial commit
* rearrange -> files moved, added, deleted etc
* update -> update code (versions, library compatibility)


### Scope - {scope}
Where the change was (i.e. the file, the component, the package).


### Subject - {subject}
Summary of the changes made.

* Must be present tense
* Written in the imperative
* First letter is not capitalized
* Does not end with a '.'
* Use these verbs : add, remove, fix, improve, refactor, update
