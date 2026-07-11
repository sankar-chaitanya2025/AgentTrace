## Why I Chose pnpm Over npm

Today I learned that **npm, pnpm, Yarn, and Bun are not frameworks—they're package managers (except Bun, which is also a JavaScript runtime).** Their primary job is to install, manage, and version the dependencies my project relies on.

For this project, I chose **pnpm** because:

* It's significantly faster than npm for installing dependencies.
* It saves disk space by storing packages in a global content-addressable store instead of duplicating them for every project.
* It uses symlinks to reference packages, making dependency management more efficient.
* It's widely adopted in modern startups, especially those building AI and developer tools.
* It works exceptionally well with monorepos, which gives me flexibility if AgentTrace later grows into multiple packages (SDK, dashboard, workers, etc.).

### What I Learned

* **Node.js** is the JavaScript runtime that executes my code.
* **npm** comes bundled with Node.js and is the default package manager.
* **pnpm** is an alternative package manager that is faster and more storage-efficient.
* **Yarn** was created to improve on npm's earlier performance issues, but today pnpm is often the preferred choice for new projects.
* **Bun** is more than a package manager—it's an all-in-one JavaScript runtime, package manager, bundler, and test runner.

For a modern production-grade Next.js application like **AgentTrace**, **Node.js + pnpm** is a solid, industry-standard combination.
