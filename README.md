# Autism Hub

Autism Hub is an autism-focused web project with a TypeScript frontend and a dedicated area for game development. The repository includes game requirements and design documents for contributors interested in shaping how the games work and how people interact with them.

[Report a bug](https://github.com/divyansh-07p/Autism-hub/issues/new) · [Browse issues](https://github.com/divyansh-07p/Autism-hub/issues) · [View pull requests](https://github.com/divyansh-07p/Autism-hub/pulls)

## Quick start

Install [Node.js](https://nodejs.org/), which includes npm, and run the following commands.

```bash
git clone https://github.com/divyansh-07p/Autism-hub.git
cd Autism-hub
npm ci
npm run dev
```

Open the local URL printed by Vite in your terminal.

## Project structure

| Path | What you'll find |
| --- | --- |
| [`src/`](src/) | Frontend source code |
| [`Games/`](Games/) | Game requirements and design documents |
| [`server.py`](server.py) | Python server code |
| [`package.json`](package.json) | Frontend dependencies and npm scripts |

The frontend uses **TypeScript**, **Vite**, and **Tailwind CSS**. **ESLint** configuration is included for checking code quality.

## Contributing

Contributions are welcome, including bug reports, documentation fixes, and feedback on accessibility or game interactions.

- **Report a bug.** Include the page or game, steps to reproduce the issue, what you expected, and what happened. Your browser and device can help others reproduce it.
- **Suggest a change.** Open an issue describing who the change would help and what it would improve. For game changes, start with the requirements and design documents in [`Games/`](Games/).
- **Submit a pull request.** Fork the repository, create a branch, and keep the change focused. Describe what changed and how you tested it. Include screenshots or a short recording for visual changes when helpful.

When updating an interface or game, pay particular attention to clear instructions, visible keyboard focus, and interactions that work without relying on color alone.
