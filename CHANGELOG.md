# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [v1.6.0] - 2026-11-26

### Added

- Adopt @nlabrazi/nuxt-layer and align Umami website ID with nabster.dev

## [v1.5.9] - 2026-11-24

### Changed

- Update dependencies and renovate config

## [v1.5.8] - 2026-11-23

### Changed

- Publish static portfolio-3d to GHCR with runtime Web3Forms config

## [v1.5.7] - 2026-11-20

### Changed

- Update vue and config-vitest dependencies

## [v1.5.6] - 2026-11-19

### Changed

- Update config-vitest dependency to v0.2.2 and add coverage configuration

## [v1.5.5] - 2026-11-18

### Changed

- Setup vitest for unit testing

## [v1.5.4] - 2026-11-15

### Changed

- Cleanup renovate configuration
- Update dependencies including nuxt, vue and fontawesome
- Update renovate configuration
- Remove renovate PR notification stage
- Update dependencies and configuration files

## [v1.5.3] - 2026-11-13

### Changed

- Add renovate configuration file

## [v1.5.2] - 2026-09-19

### Changed

- Add start notification and simplify success/failure messages

## [v1.5.1] - 2026-09-19

### Changed

- Add notification to telegram on ci success or failure
- Add Jenkinsfile for CI pipeline

## [v1.5.0] - 2026-09-09

### Added

- Implement Web3Forms contact form with hCaptcha integration

## [v1.4.0] - 2026-09-08

### Added

- Add anchor navigation with smooth scrolling and reduced motion support
- Add multi-language support with French, English and Arabic
- Add keyboard navigation and focus management for modal dialogs and form elements
- Add browser tests for image lightbox with playwright

### Changed

- Extract starfield logic into reusable utils and improve test coverage
- Update Dockerfile to use Node.js 24 and static generation with nginx

## [v1.3.1] - 2026-04-30

### Changed

- Refactoring tech stack in projects.ts and docker-compose.yml

## [v1.3.0] - 2026-04-30

### Added

- Add new images for portfolio projects

## [v1.2.0] - 2026-04-22

### Added

- Add new features to SocialLinks component and btn-pulse.client.ts plugin
- Update live site URL and OG image in SEO meta tags
- Add new images and video files
- Update CSS files and Nuxt configuration for better performance and user experience

### Changed

- Refactoring and updating dependencies
- Refactoring and updating Vue components, data files and types
- Refactor social links and navigation utilities to use a more centralized approach
- Update FooterBar.vue, Contact.vue and Projects.vue files to improve readability and maintainability

## [v1.1.0] - 2026-04-22

### Added

- Add shouldDisableOnMobile function to Starfield component

## [v1.0.2] - 2026-04-18

### Changed

- Update umami website id in nuxt.config.ts

## [v1.0.1] - 2026-04-16

### Fixed

- Remove Simple Analytics from plugins

## [v1.0.0] - 2026-04-16

### Added

- Add SEO meta tags to pages
- Rework projects & replace old with new
- Adding videos for projects
- Adding education & hobbies sections
- New cursor + onclick effect
- Responsive navbar & progress bar
- Social buttons + top button
- Stylizing title & cards + fix home button
- Add project media hover overlay and polish
- Add reveal-on-scroll micro animations
- Adding cursor-glow
- Add subtle 3D starfield background to hero
- Adjust container width and section spacing
- Contact section with info card and send message form
- Projects filter and active header nav
- Apply biome format will lint later
- Improve typography and hero layout
- Style base dark UI with glass cards and glow
- Base one-page + sections with data

### Changed

- Add simple-analytics + remove umami
- Fix docker + install umami
- Add fontawesome + add & convert videos for projects
- Split & rework css
- Feat(ui) new footer + fix reveal directive SSR-safe

### Fixed

- Fix package dependencies

## [v0.1.0] - 2026-02-08

### Changed

- Setup & config app
