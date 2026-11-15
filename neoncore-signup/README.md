# NEONCORE Signup

A responsive signup interface for **NEONCORE**, built as part of a collaborative build-camp project. The project focuses on presenting a clear registration experience with a visual direction supported by custom typography and image assets.

## Overview

NEONCORE Signup is a frontend project centered on a user registration experience. The interface uses the Orbitron typeface for its distinctive display styling and JetBrains Mono for a technical, monospace feel.

## Live Demo: https://neoncore-signup.netlify.app/

## Repository

**GitHub:** `<https://github.com/esther-kentomahun/NEONCORE_SIGNUP.git>`

## Tech Stack

- **Vite** --- frontend development server and build tooling
- **HTML**
- **Tailwind CSS**
- **JavaScript**
- **Custom fonts:** Orbitron and JetBrains Mono

## Project Structure

The project uses Vite's standard public assets approach. Fonts and images are stored separately inside `public/`.

```text
NEONCORE_SIGNUP/
├── public/
│   ├── fonts/
│   │   ├── orbitron/
│   │   └── ...
│   └── images/
├── src/
│   └── ...
├── index.html
├── package.json
└── vite.config.js
```

## Getting Started

### Installation

1.  Clone the repository:

    ```bash
    git clone <https://github.com/esther-kentomahun/NEONCORE_SIGNUP.git>
    ```

2.  Move into the project directory:

    ```bash
    cd NEONCORE_SIGNUP
    ```

3.  Install dependencies:

    ```bash
    npm install
    ```

4.  Start the development server:

    ```bash
    npm run dev
    ```

5.  Open the local URL printed in your terminal (Vite commonly uses
    `http://localhost:5173`).

### Production Build

To create an optimized production build:

```bash
npm run build
```

To preview the production build locally:

```bash
npm run preview
```

## Custom Assets and Typography

The project includes local font files in `public/fonts/` and image
assets in `public/images/`.

The Orbitron font was confirmed working from this public path:

```css
@font-face {
  font-family: "Orbitron";
  src: url("/fonts/orbitron/orbitron-variable.ttf") format("truetype");
  font-style: normal;
  font-weight: 100 900;
  font-display: swap;
}
```

Use root-relative public paths (for example, `/fonts/...` and `/images/...`) when referencing these files from the app. Do not add `/assets` to these paths unless the files are actually located there.

## Challenges Faced

### 1. Loading local fonts correctly

Getting the custom fonts to load from the project required checking the relationship between the Vite `public/` directory and the paths used in CSS. An incorrect `/assets` prefix prevented the font from resolving.

**What I learned:** Vite serves files placed in `public/` from the site root. Referencing the font as `/fonts/orbitron/orbitron-variable.ttf` resolved the path correctly. Both local `@font-face` loading and Google Fonts loading were tested; using the local font files kept the typography assets with the project.

### 2. Managing Git branches and remote changes

Working with the `main` branch and the feature branch (`feature/NEONCORE-SIGNUP`) involved checking which branch contained the latest commit and comparing local and remote branch histories. There was also some troubleshooting around Git command syntax and the remote tracking branch.

**What I learned:** Check the current branch and working tree before pushing, fetch remote updates when needed, and compare branches using
Git's correct revision-range syntax. The agreed workflow for this project was to commit changes on the feature branch before merging or pushing changes to `main`.

Useful commands:

```bash
git status
git branch -a
git fetch origin
git log --oneline --decorate --all
git diff main...feature/NEONCORE-SIGNUP
```

### 3. Resolving the deployment 404

A deployment to Netlify returned a 404 page. During troubleshooting, the feature branch was identified as the branch being deployed, so the deployment's branch selection and build configuration needed to be checked.

**What I learned:** A successful deployment process requires more than connecting a repository. Confirm that the intended branch is selected, that the build command matches the project, and that the publish directory points to Vite's production output (`dist`). For a Vite project, the usual settings are:

- **Build command:** `npm run build`
- **Publish directory:** `dist`

If the project is deployed from a feature branch, verify that this is intentional and that the branch contains the latest working version.

## Development Workflow

The project was developed using a feature-branch workflow:

```bash
git checkout -b feature/NEONCORE-SIGNUP
git add .
git commit -m "Describe your changes"
git push -u origin feature/NEONCORE-SIGNUP
```

After reviewing and testing the feature branch, merge it into `main` according to the repository workflow.

## What I Learned

- How Vite serves local files from the `public/` directory.
- How to load custom fonts with CSS `@font-face`.
- How to troubleshoot Git branches and remote tracking references.
- How to investigate a Netlify 404 by checking the deployed branch and build/publish settings.
- The importance of verifying a production build before deployment.

## Acknowledgements

Built as part of the TechWithChinaza build-camp project. Thanks to the organizer, mentor, and collaborators who contributed to the learning and development process.
