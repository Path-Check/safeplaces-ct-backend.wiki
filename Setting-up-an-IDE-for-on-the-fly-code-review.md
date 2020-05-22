# Setting up an IDE for on-the-fly code review

## Code review frameworks used
- [Prettier](https://prettier.io/) for normalizing code styles
- [ESLint](https://eslint.org/) for identifying problematic code patterns and catching errors

### Command Line

**Lint code:** `npm run lint` or `yarn lint`.

**Format code:** `npm run format` or `yarn format`.

> ⚠️ To ensure there are no merge conflicts due to code styling, **run both of the above functions before you stage your files or commit.**

### VS Code

Install the [Prettier extension](https://marketplace.visualstudio.com/items?itemName=esbenp.prettier-vscode).

Then, apply the below modifications to your VSCode `settings.json`:
```json
{
  "editor.defaultFormatter": "esbenp.prettier-vscode",
  "[javascript]": {
    "editor.defaultFormatter": "esbenp.prettier-vscode"
  }
}
```

Install the [ESLint extension](https://marketplace.visualstudio.com/items?itemName=dbaeumer.vscode-eslint).

Now, your editor should be integrated with the code review tools.

### Webstorm (JetBrains)

The two plugins should be bundled with the vanilla Webstorm installation.

Webstorm should automatically detect and process `.eslintrc` and `.prettierrc` automatically.