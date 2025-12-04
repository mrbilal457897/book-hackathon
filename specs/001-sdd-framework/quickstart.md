# Quickstart: Spec-Driven Development Framework for Physical AI & Humanoid Robotics

This quickstart guide provides a rapid introduction to setting up and using the Spec-Driven Development (SDD) framework for the Physical AI & Humanoid Robotics textbook.

## 1. Project Setup (Docusaurus)

The documentation for the textbook is built using Docusaurus. To set up a new project or work on existing documentation:

1.  **Initialize Docusaurus**: If starting a new documentation project, initialize a Docusaurus classic template.
    ```bash
    npx create-docusaurus@latest my-robotics-docs classic
    cd my-robotics-docs
    ```
2.  **Organize Documentation**: Create or organize your documentation content within the `docs/` folder. Use modular chapters and define categories in `sidebars.js` for structured navigation.

## 2. Spec-Driven Development Workflow

The core of this framework is the SDD workflow, applied to every chapter, lab, and code artifact.

1.  **Specification (Spec)**: Start by defining a precise `spec.md` for your artifact. This includes:
    -   ID, title, description, purpose & success criteria.
    -   Inputs/outputs, preconditions.
    -   Functional and Non-Functional Requirements (FRs, NFRs).
    -   Failure modes, mitigations, and validation tests.
    -   Deliverables.
    (Refer to `specs/001-sdd-framework/spec.md` and `data-model.md` for detailed structure).
2.  **Outline**: Develop a high-level outline based on the spec.
3.  **Draft**: Write the content, keeping chapters short, visual, and example-driven.
4.  **Review**: Conduct peer reviews against the spec and constitution.
5.  **Finalize**: Incorporate feedback and finalize the artifact.

## 3. Code & Simulations

For algorithms and simulations, use Python snippets directly integrated into your Docusaurus markdown files. Ensure these snippets are runnable and exemplify the concepts discussed.

## 4. Quality & Validation

Adhere to the project's `constitution.md` for quality checks, including clarity, structure, ethics, and coherence. Each chapter and lab will be peer-reviewed and validated against measurable success criteria.

## 5. Build and Preview

To build and preview your Docusaurus site locally:

```bash
npm install
npm run start
```
This will start a local development server and open your documentation in a browser.