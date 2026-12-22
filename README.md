# XAuth Ecosystem Official Website

> [!IMPORTANT]
> **Project Archived**
>
> This repository is archived and no longer maintained. Maintenance overhead for a standalone Next.js web app proved too heavy relative to its value, so the project is no longer actively supported.
>
> **Why this project existed**
>
> - It provided a dedicated Next.js 16 / React 19 storefront and Markdown-it documentation viewer for the `XAuth Ecosystem` brand, with deployment workflows for GitHub Pages and Vercel.
>
> **Why it is archived**
>
> - Keeping a separate frontend stack (Next.js, Tailwind Typography, client-side Markdown rendering, and CI/CD pipelines) updated alongside the core repositories added friction without paying off.
> - Active repositories and documentation live under [`newlandpe`](https://github.com/newlandpe).
>
> The source code remains available for reference. You are welcome to fork this repository under the terms of the license.

[![Deploy Next.js site to Pages](https://github.com/newlandpe/nextjs-xauth-site/actions/workflows/deploy.yml/badge.svg)](https://github.com/newlandpe/nextjs-xauth-site/actions/workflows/deploy.yml)
[![License: CSSM Unlimited License v2.0](https://img.shields.io/badge/License-CSSM%20Unlimited%20License%20v2.0-blue.svg?logo=opensourceinitiative)](LICENSE)
[![Next.js Version](https://img.shields.io/github/package-json/dependency-version/newlandpe/nextjs-xauth-site/next?filename=package.json&logo=next.js&color=black)](https://nextjs.org/)

This repository contains the source code for the official XAuth Ecosystem website. The site serves as a central hub for identity management solutions, providing access to documentation, downloads, and community resources.

![XAuth website preview](assets/hero-screenshot.png)

## Technologies Used

- **TypeScript / React 19**: Core framework (Next.js 16.1.1)
- **Tailwind CSS**: Modern styling with Typography plugin for documentation
- **Markdown-it**: Powerful Markdown parser for dynamic documentation rendering
- **FontAwesome**: High-quality vector iconography for the UI

## Getting Started

To deploy a local copy of the project for development or testing, follow these simple steps.

### Prerequisites

Before you begin, ensure you have the following tools installed:

- Node.js (v18.0 or higher)
- npm / yarn / pnpm

### Installation

1. Clone the repository:
   ```bash
   git clone https://github.com/newlandpe/nextjs-xauth-site.git
   ```
2. Install dependencies:
   ```bash
   npm install
   ```

### Usage

To start the development server with hot-reload:

```bash
npm run dev
```

Open [http://localhost:3000](http://localhost:3000) with your browser to see the result. You can start editing the page by modifying `app/page.tsx`.

### Deployment

This project is optimized for deployment on the **Vercel Platform** or **GitHub Pages**.

To create an optimized production build:
```bash
npm run build
```

To start the production server:
```bash
npm run start
```

## Contributing

Contributions are welcome and appreciated! Here's how you can contribute:

1. Fork the project
2. Create your feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

Please make sure to update tests as appropriate and adhere to the existing coding style.

## License

This project is licensed under the CSSM Unlimited License v2.0 (CSSM-ULv2). See the [LICENSE](LICENSE) file for details.
