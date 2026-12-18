# TRIWYN POS — Desktop Point of Sale

An offline-oriented retail and restaurant point-of-sale project with a Windows desktop shell and web interface.

[Product website](https://trywin-pos.vercel.app/) · [Source code](https://github.com/RusaithMhd/POS-Desktop-App)

## Overview

TRIWYN POS is designed for everyday store operations: billing, inventory, accounting and administration. The desktop architecture combines Electron, a Next.js interface and local SQL storage, with Supabase-backed services where configured. The public product site presents trial and activation workflows.

## Technology

| Layer | Stack |
| --- | --- |
| Interface | React 18, Next.js 14, TypeScript, Tailwind CSS |
| Desktop | Electron, electron-builder |
| Local data | sql.js, Drizzle ORM |
| Integration | Supabase, Node.js |
| Forms and state | React Hook Form, Zod, Zustand |
| Testing | Vitest, Testing Library |

## Architecture

The source separates application, domain, feature and infrastructure responsibilities under `src/`. The web routes and desktop runtime serve different use cases; this separation allows the same UI and business workflow concepts to be maintained without conflating the public landing page with a packaged application.

## Local development

Use a supported Node.js version compatible with the dependency lockfile and Electron toolchain. Copy the existing environment template, configure isolated demo integrations, and keep credentials server-side.

```bash
npm ci
cp .env.example .env.local
npm run dev
```

On Windows PowerShell, use `Copy-Item .env.example .env.local` instead of the copy command.

The environment template includes public Supabase and support settings as well as sensitive administrator/mail settings. Replace placeholders with safe development values; never commit credentials or embed privileged secrets in an Electron renderer or public bundle.

| Command | Purpose |
| --- | --- |
| `npm run dev` | Web development |
| `npm run desktop:dev` | Next.js development server and Electron shell |
| `npm run test` | Run Vitest |
| `npm run lint` | Run configured Next.js 14 lint command |
| `npm run build` | Web production build |
| `npm run desktop:dist` | Desktop build and packaging |

## Desktop release checklist

- [ ] Install a fresh Windows build on a disposable test machine.
- [ ] Verify local transaction persistence, offline workflows and backup/restore behavior.
- [ ] Verify receipt hardware, roles, permissions and activation in a safe test environment.
- [ ] Confirm packaging artifacts and publish release notes with supported OS/version details.

The website is not a substitute for a tested desktop installer. Do not present hardware compatibility, offline functionality or licensing flows as release-verified until these checks pass.

> Development status: repository structure and scripts are documented here. A clean build, full workflow test, accessibility audit and production deployment verification are still required.
