_`Written by @tekamoment`_

_`Lifted from github.com/galacemiguel/floorreader.wiki`_

### Rationale

In order to better organize our efforts spread across the project and to have a better overview of what’s being worked on at a time, follow this convention when creating remote branches: **`[type]/[branch-details]`**.

## Branch types
### `setup`
Use this branch type when changes are made to the project environment (e.g. appending `requirements.txt`, changing the `.gitignore`, reorganizing file structure).

Example: `setup/append-package-requirements`

### `feature`
Use this branch type for implementing new functionality.

Example: `feature/initial-pdf-sanitization`

### `bugfix`
Use this branch type when debugging features that already reside on the `master` branch.

Example: `bugfix/resolve-errant-crashes`

### `optimization`
Similarly, use this type when making improvements (that aren’t bug fixes) to an already-rebased feature.

Examples: `optimization/improve-text-scraping`

### `refactor`
Use this branch type for creating structural changes to the code without altering its external behavior.

Examples: `refactor/app-main`