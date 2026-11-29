<a id="readme-top"></a>

<!-- PROJECT SHIELDS -->
[![Contributors][contributors-shield]][contributors-url]
[![Forks][forks-shield]][forks-url]
[![Stargazers][stars-shield]][stars-url]
[![Issues][issues-shield]][issues-url]
[![Proprietary License][license-shield]][license-url]
[![LinkedIn][linkedin-shield]][linkedin-url]

<!-- TABLE OF CONTENTS -->
<details>
  <summary>Table of Contents</summary>
  <ol>
    <li>
      <a href="#about-the-project">About The Project</a>
      <ul>
        <li><a href="#description">Description</a></li>
        <li><a href="#core-features">Core Features</a></li>
        <li><a href="#built-with">Built With</a></li>
      </ul>
    </li>
    <li>
      <a href="#getting-started">Getting Started</a>
      <ul>
        <li><a href="#prerequisites">Prerequisites</a></li>
        <li><a href="#installation">Installation</a></li>
        <li><a href="#configuration">Configuration &amp; Contact Form</a></li>
        <li><a href="#languages">Multilingual Support (i18n)</a></li>
        <li><a href="#docker-deployment">Docker &amp; CI/CD Deployment</a></li>
        <li><a href="#tests">Tests &amp; Quality Assurance</a></li>
      </ul>
    </li>
    <li>
      <a href="#contributing">Contributing</a>
      <ul>
        <li><a href="#license">License</a></li>
        <li><a href="#contact">Contact</a></li>
      </ul>
    </li>
  </ol>
</details>

<!-- ABOUT THE PROJECT -->
<a id="about-the-project"></a>
# 🧠 About The Project — Portfolio 3D

<p align="center">
  <a href="https://www.nabster.dev/">
    <img src="app/assets/images/screenshot.png" alt="Portfolio 3D Screenshot" width="100%" />
  </a>
</p>

<a id="description"></a>
### ℹ️ Description

**Portfolio 3D** is Nabil Labrazi's interactive developer portfolio showcasing projects, skills, experience, education, and hobbies at [nabster.dev](https://www.nabster.dev/). Built with **Nuxt 4**, **Vue 3**, **Three.js**, **TypeScript**, and **Tailwind CSS**, it renders statically across three languages with a custom dual-layer WebGL starfield hero.

- 🌌 **Interactive 3D Three.js Starfield**: Single-canvas WebGL dual star layer (`app/components/hero/Starfield.vue`) tuned for `30–244 Hz` displays with responsive resizing, tab pause recovery, and clean resource disposal.
- 🌍 **Trilingual Static Site (`@nuxtjs/i18n`)**: French (`/`), English (`/en/`), and Arabic (`/ar/` with full RTL layout), prerendered statically with localized metadata.
- 📁 **Filterable Project Showcase & Accessible Lightbox**: Filterable and paginated project cards with keyboard-accessible image lightbox dialogs (Enter/Space open, Escape close, focus trap & restoration).
- 🧭 **Accessible Anchor Navigation**: Native fragment links (`#projects`, etc.) with sticky-header offset and `prefers-reduced-motion` compliance across all locales.
- ✉️ **Web3Forms + hCaptcha Contact Form**: Lazy-loaded spam protection with direct email fallbacks and runtime configuration injection for Docker/Nginx deployments.
- 📈 **Analytics & Health Layer (`@nlabrazi/nuxt-layer`)**: Integrated self-hosted **Umami** analytics (`nabster.dev`) and `/api/health` (`service: 'portfolio-3d'`).

---

<a id="core-features"></a>
## ⚡ Core Features

- **Structured Sections (`app/components/sections/`)**: `Hero`, `About`, `Skills`, `Experience`, `Education`, `Projects`, `Misc`, and `Contact`.
- **Static Prerendering (`npm run generate`)**: Generates static HTML/CSS/JS bundles for `/`, `/en/`, and `/ar/` ready for Nginx serving.
- **Runtime Container Configuration**: The production `nginx:alpine` image runs [`docker/40-runtime-config.sh`](docker/40-runtime-config.sh) at container startup to materialize `NUXT_PUBLIC_WEB3FORMS_ACCESS_KEY` into `/runtime-config.js`, decoupling image builds from environment configuration.
- **Shared Tooling Standards**: Configured with `@nlabrazi/config-biome`, `@nlabrazi/config-vitest`, `@nlabrazi/config-playwright`, `@nlabrazi/tsconfig`, and `@nlabrazi/nuxt-layer`.

---

<a id="built-with"></a>
### 🏗️ Built With

* [![Nuxt 4][Nuxt.js]][Nuxt-url]
* [![Vue 3][Vue.js]][Vue-url]
* [![Three.js][Three.js]][Three-url]
* [![TypeScript][TypeScript.js]][TypeScript-url]
* [![TailwindCSS][TailwindCSS.js]][TailwindCSS-url]
* [![Docker][Docker.io]][Docker-url]
* [![Biome][Biome.js]][Biome-url]
* [![Vitest][Vitest.js]][Vitest-url]
* [![Playwright][Playwright.js]][Playwright-url]

<p align="right">(<a href="#readme-top">back to top</a>)</p>

---

<!-- GETTING STARTED -->
<a id="getting-started"></a>
# ✅ Getting Started

<a id="prerequisites"></a>
### 📋 Prerequisites

- **Node.js 24 LTS** (see [`.nvmrc`](.nvmrc) — run `nvm install && nvm use`) and `npm`
- **Docker** & **Docker Compose** (optional, for containerized dev and Nginx preview/tests)
- GitHub Packages authentication in `~/.npmrc` for `@nlabrazi/*` shared packages (`@nlabrazi:registry=https://npm.pkg.github.com/`)

<a id="installation"></a>
### 💻 Installation

```bash
# Clone the repository
git clone https://github.com/nlabrazi/portfolio-3d.git
cd portfolio-3d

# Copy environment template
cp .env.example .env

# Install dependencies
npm ci

# Start the development server (http://localhost:3000)
npm run dev
```

<a id="configuration"></a>
### 🧩 Configuration & Contact Form (Web3Forms)

Configure [`.env.example`](.env.example) variables in `.env`:

1. Create or select your form in [Web3Forms](https://app.web3forms.com/) and verify the destination email address.
2. Set `NUXT_PUBLIC_WEB3FORMS_ACCESS_KEY` in `.env`. This is a public browser form identifier (not a private account API token).
3. Enable **hCaptcha** in the Web3Forms form spam settings. The app uses Web3Forms' documented free hCaptcha site key; no separate hCaptcha account is required.
4. In local Docker dev, recreate the container after changing `.env`:
   ```bash
   docker compose up -d --force-recreate app
   ```
   In the production `nginx:alpine` Docker image, pass `NUXT_PUBLIC_WEB3FORMS_ACCESS_KEY` as a container environment variable — `docker/40-runtime-config.sh` writes `/runtime-config.js` on startup.

When the key is unset, the contact form remains gracefully unavailable while direct email links stay accessible. hCaptcha loads lazily on interaction; errors, expired CAPTCHAs, rate limits, and timeouts preserve the user's message without automatic retries.

Official references: [Vue integration](https://docs.web3forms.com/how-to-guides/js-frameworks/vue-js) · [API reference](https://docs.web3forms.com/getting-started/api-reference) · [hCaptcha setup](https://docs.web3forms.com/getting-started/customizations/spam-protection/hcaptcha) · [Public access keys](https://docs.web3forms.com/getting-started/faq)

<a id="languages"></a>
### 🌍 Multilingual Support (i18n)

The header switches between French (`/`), English (`/en/`), and Arabic (`/ar/`, RTL layout). The selected language is persisted in the URL with no automatic browser-language redirect.

- Translation catalogs live in `i18n/locales/{fr,en,ar}.json`. Update all three catalogs when adding or modifying copy (product and technology names stay unchanged).
- `npm run generate` prerenders all three routes with localized SEO metadata.
- Unit tests (`tests/unit/locales.test.ts`) verify catalog completeness; Playwright tests (`tests/e2e/languages.spec.ts`) validate switching, reloads, RTL direction, metadata, and mobile overflow.

<a id="docker-deployment"></a>
### 🐳 Docker & CI/CD Deployment

#### Local Docker Development

```bash
docker compose up --build
```

When dependencies change, refresh the dependency volume:

```bash
docker compose stop app
docker compose run --rm --no-deps app npm ci
docker compose up -d app
```

#### Production Image & Jenkins Pipeline

- **Multi-Stage [`Dockerfile`](Dockerfile)** (`node:24-bookworm-slim` -> `nginx:alpine`):
  - `base`: installs dependencies using a BuildKit `npmrc` secret for `@nlabrazi/*` packages.
  - `build`: runs `npm run generate` to produce `.output/public`.
  - `prod`: serves `.output/public` via `nginx:alpine` with [`docker/40-runtime-config.sh`](docker/40-runtime-config.sh) injecting runtime Web3Forms configuration.
- **Jenkins ([`Jenkinsfile`](Jenkinsfile))**: Uses `nabster-ci`'s `standardNodePipeline` (`image: 'node:24'`, `dockerImage: 'portfolio-3d'`, `dockerTarget: 'prod'`) to run linting, typechecking, unit tests, static build, and publish the production image to **GHCR**.
- **Renovate ([`renovate.json`](renovate.json))**: Automated dependency updates targeting `staging`.

<a id="tests"></a>
### 🧪 Tests & Quality Assurance

```bash
# Biome lint & format check / auto-fix (@nlabrazi/config-biome)
npm run check
npm run check:write

# TypeScript & Vue typechecking
npm run typecheck

# Unit tests & coverage (Vitest: starfield physics & i18n catalog completeness)
npm test
npm run test:coverage

# Static production build
npm run generate

# Docker + Nginx static delivery & runtime config integration tests
npm run test:docker

# Playwright E2E suite (builds E2E bundle with mocked Web3Forms/hCaptcha)
npx playwright install chromium
npm run test:e2e
```

Playwright E2E tests under `tests/e2e/` verify:
- **`starfield.spec.ts`**: Single-canvas dual-layer rendering across desktop, mobile, and viewport resizes.
- **`lightbox.spec.ts`**: Projects & Hobbies lightbox modals across desktop and mobile without Teleport/runtime errors.
- **`accessibility.spec.ts`**: Keyboard interactions, focus trap & restoration, contact labels/required fields, and filter/pagination states.
- **`navigation.spec.ts`**: Sticky-header offset, native anchor scrolling, history, reloads, and reduced-motion behavior across all three locales.
- **`languages.spec.ts`**: Locale switching, RTL layout, localized metadata, and overflow checks.
- **`contact.spec.ts`**: Simulated Web3Forms + hCaptcha submissions (no real emails sent; do not deploy the E2E build output — always use `npm run generate`).

<p align="right">(<a href="#readme-top">back to top</a>)</p>

---

<!-- CONTRIBUTING -->
<a id="contributing"></a>
# 🙌 Contributing

This is a proprietary repository. External contributions and Pull Requests are not accepted.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

<!-- LICENSE -->
<a id="license"></a>
### 📄 License

This project is proprietary software (**All Rights Reserved**). See [`LICENSE`](LICENSE) for full terms.

> **Third-Party Assets & Components:** Third-party brand logos and media assets under `app/assets/images/` (as well as Font Awesome and Devicon icon sets) remain the property of their respective owners and are used solely for identification and portfolio illustration.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

<!-- CONTACT -->
<a id="contact"></a>
### 📬 Contact

- 💼 [LinkedIn][linkedin-url]
- 🌐 [Live Portfolio](https://www.nabster.dev/)

<p align="right">(<a href="#readme-top">back to top</a>)</p>

<!-- MARKDOWN LINKS & IMAGES -->
[contributors-shield]: https://img.shields.io/github/contributors/nlabrazi/portfolio-3d.svg?style=for-the-badge
[contributors-url]: https://github.com/nlabrazi/portfolio-3d/graphs/contributors
[forks-shield]: https://img.shields.io/github/forks/nlabrazi/portfolio-3d.svg?style=for-the-badge
[forks-url]: https://github.com/nlabrazi/portfolio-3d/network/members
[stars-shield]: https://img.shields.io/github/stars/nlabrazi/portfolio-3d.svg?style=for-the-badge
[stars-url]: https://github.com/nlabrazi/portfolio-3d/stargazers
[issues-shield]: https://img.shields.io/github/issues/nlabrazi/portfolio-3d.svg?style=for-the-badge
[issues-url]: https://github.com/nlabrazi/portfolio-3d/issues
[license-shield]: https://img.shields.io/badge/license-Proprietary-red?style=for-the-badge
[license-url]: LICENSE
[linkedin-shield]: https://img.shields.io/badge/-LinkedIn-black.svg?style=for-the-badge&logo=linkedin&colorB=555
[linkedin-url]: https://www.linkedin.com/in/nabil-labrazi/
[Nuxt.js]: https://img.shields.io/badge/Nuxt%204-00DC82?style=for-the-badge&logo=nuxtdotjs&logoColor=white
[Nuxt-url]: https://nuxt.com/
[Vue.js]: https://img.shields.io/badge/Vue%203-4FC08D?style=for-the-badge&logo=vuedotjs&logoColor=white
[Vue-url]: https://vuejs.org/
[Three.js]: https://img.shields.io/badge/Three.js-000000?style=for-the-badge&logo=threedotjs&logoColor=white
[Three-url]: https://threejs.org/
[TypeScript.js]: https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white
[TypeScript-url]: https://www.typescriptlang.org/
[TailwindCSS.js]: https://img.shields.io/badge/TailwindCSS-06B6D4?style=for-the-badge&logo=tailwindcss&logoColor=white
[TailwindCSS-url]: https://tailwindcss.com/
[Docker.io]: https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white
[Docker-url]: https://www.docker.com/
[Biome.js]: https://img.shields.io/badge/Biome-60A5FA?style=for-the-badge&logo=biome&logoColor=white
[Biome-url]: https://biomejs.dev/
[Vitest.js]: https://img.shields.io/badge/Vitest-6E9F18?style=for-the-badge&logo=vitest&logoColor=white
[Vitest-url]: https://vitest.dev/
[Playwright.js]: https://img.shields.io/badge/Playwright-2EAD33?style=for-the-badge&logo=playwright&logoColor=white
[Playwright-url]: https://playwright.dev/
