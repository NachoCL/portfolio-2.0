# Agent rules

Shared rules for every coding agent in this repository.

## Project

Personal portfolio: Next.js 15 (App Router), React 19, Tailwind CSS 3, GSAP and Lenis. It is a fork of
[Tajmirul/portfolio-2.0](https://github.com/Tajmirul/portfolio-2.0): keep the attribution in `README.md`,
`LICENSE` and the site credit.

- `app/`: routes, with the sections of each page in `_components/`.
- `components/`: shared components.
- `context/`: language and theme, both stored in the browser.
- `lib/data.en.ts` and `lib/data.es.ts`: all the content of the site, typed by `IData` in `types/index.ts`.

## This repository is public

- Never commit secrets, private data or anything about other projects. Git history is public too.
- Only publish personal details the owner has asked to show.

## Language

- Code, comments, commits and pull requests in English.
- Text shown to visitors lives in both data files, never inside a component. Change both languages
  together and keep the same project `slug` in both.
- Replies to the owner in Castilian Spanish.

## Working rules

- Reuse what exists before adding code or a dependency.
- Use the colour tokens of `app/globals.css`, so that both the dark and the light theme work.
- Check every visual change at phone and desktop width, in both themes and both languages.
- Keep it accessible: keyboard, visible focus, alternative text and `prefers-reduced-motion`.
- Never invent experience, clients, figures or dates. Ask the owner.
- Use npm. `package-lock.json` is the current lockfile; `pnpm-lock.yaml` is a leftover of the fork.
- Work on a branch and open a pull request to `main`. Small Conventional Commits.

## Done means

`npm ci`, `npm run lint` and `npm run build` pass, and you have looked at the result in a browser. There
is no CI and there are no tests, so run them yourself and say so in the pull request.
