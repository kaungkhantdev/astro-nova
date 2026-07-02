# Astro Starter Kit: Basics

```sh
npm create astro@latest -- --template basics
```

> 🧑‍🚀 **Seasoned astronaut?** Delete this file. Have fun!

## 🚀 Project Structure

Inside of your Astro project, you'll see the following folders and files:

```text
my-astro-frontend/
├── public/                 # Static, uncompiled assets (favicon, fonts, robots.txt)
├── src/
│   ├── assets/             # Images to be optimized by Astro
│   ├── components/         # Reusable UI elements
│   │   ├── layout/         # Header.astro, Footer.astro
│   │   └── ui/             # Button.astro, Card.astro, TextInput.astro
│   ├── layouts/            # Page templates (e.g., BaseLayout.astro)
│   ├── lib/                # Integration logic for your NestJS backend
│   │   ├── apiClient.ts    # Fetch/Axios instance configured with NestJS base URL
│   │   └── services/       # Specific API calls (e.g., user.service.ts, post.service.ts)
│   ├── pages/              # File-based routing (UI only, no backend API routes)
│   │   ├── blog/           # e.g., [...id].astro (Fetching data from NestJS here)
│   │   ├── 404.astro
│   │   └── index.astro
│   ├── styles/             # Global CSS or Tailwind imports
│   ├── types/              # TypeScript interfaces mirroring your NestJS DTOs
│   │   ├── user.type.ts
│   │   └── post.type.ts
│   └── utils/              # Frontend-only helpers (date formatters, validators)
├── .env                    # Environment variables (e.g., PUBLIC_API_URL)
├── astro.config.mjs        # Astro configuration
├── package.json
└── tsconfig.json           # TypeScript configuration
```

To learn more about the folder structure of an Astro project, refer to [our guide on project structure](https://docs.astro.build/en/basics/project-structure/).

## 🧞 Commands

All commands are run from the root of the project, from a terminal:

| Command                   | Action                                           |
| :------------------------ | :----------------------------------------------- |
| `npm install`             | Installs dependencies                            |
| `npm run dev`             | Starts local dev server at `localhost:4321`      |
| `npm run build`           | Build your production site to `./dist/`          |
| `npm run preview`         | Preview your build locally, before deploying     |
| `npm run astro ...`       | Run CLI commands like `astro add`, `astro check` |
| `npm run astro -- --help` | Get help using the Astro CLI                     |

## 👀 Want to learn more?

Feel free to check [our documentation](https://docs.astro.build) or jump into our [Discord server](https://astro.build/chat).
