# Copilot Instructions for code-lab-experiments

## Project Purpose
**code-lab-experiments** is a structured sandbox for prototyping, sketching ideas, and testing implementations before moving them to main repositories. It serves three primary functions:
1. **Experiments** - Feature sketches organized by category (UI, API, logic, utils)
2. **Playground** - TypeScript tests, mock data, and flow diagrams
3. **Docs** - Book writing projects, reusable templates, and workflow checklists

## Architecture & Organization

### Experiments Directory
- **`experiments/feature_name`** - Template for copying when starting new experiments; delete after validating
- **`experiments/ui`** - React components, UI prototypes, component stories
- **`experiments/api`** - API stubs, route handlers, contract definitions, client code examples
- **`experiments/logic`** - Algorithms, service implementations, state machines
- **`experiments/utils`** - Shared utilities, helpers, cross-cutting functions
- **Always use `.gitkeep` files** to preserve empty directories

### Playground Directory
- **`ts-tests`** - TypeScript scratch work, language feature validation, quick tests
- **`mock-data`** - Test fixtures, sample payloads, example data structures
- **`flows`** - Sequence diagrams, state charts, architecture sketches (Mermaid, PlantUML format preferred)

### Docs Directory
- **`books/`** - Writing projects with structured manifest, drafts, research, notes
- **`templates/`** - Reusable guides: `chapter-template.md`, `outline-template.md`, `research-note-template.md`
- **`workflows/`** - Process guides to copy and adapt per project (do NOT edit originals)

## Key Workflow Patterns

### Starting an Experiment
1. Identify the category: Is this UI, API, logic, or utils?
2. Copy the `experiments/feature_name` template into the appropriate subdirectory
3. Keep artifacts small and focused; move to main repo when ready
4. Document any findings in `docs/` for future reference

### Moving Work to Main Repo
An experiment is ready to move when it meets these criteria:
- **Tests**: Has unit or integration tests that validate core behavior
- **Documentation**: Includes a `README.md` explaining purpose, usage, and API
- **Ownership**: A clear owner or team is assigned to maintain it
- **Clean state**: Temporary code, debug files, and TODO comments have been resolved

### Book/Writing Projects
Follow the **Writing Process** (see `docs/workflows/writing-process.md`):
1. **Clarify** - Update `book-manifest.md` with title, premise, audience, tone
2. **Outline** - Use `outline-template.md` and seek feedback
3. **Research** - Capture sources in `research-note-template.md`
4. **Draft** - Write chapters in `chapter-template.md`; version in `drafts/`
5. **Revise** - Update structure, resolve notes and open questions
6. **Publish** - Run `publishing-checklist.md` before sharing

### Template & Checklist Usage
- **Copy templates** for each project; do NOT edit originals in `templates/` or `workflows/`
- **Checklists** (e.g., `publishing-checklist.md`) are process guides to duplicate and customize
- **Book manifests** keep scope and goals visible as projects evolve

## File Naming & Structure Conventions
- Markdown files: `kebab-case.md`
- Directories: `kebab-case/`
- Templates include prompts (e.g., "- chapter title:") to clarify intent
- Use `README.md` in directories to explain purpose and organization
- Open questions should be flagged and logged (e.g., "TODO", "QUESTION:")

## Critical Principles
- **Small, focused artifacts** - Experiments are sketches, not final code
- **Document moves** - Add a note in `docs/` when moving validated work to main repo
- **Reuse templates** - Copy, don't edit originals; customize per project
- **Keep manifests updated** - Book manifests and publishing checklists reflect current state
- **Cross-reference with `.gitkeep`** - Empty directories should have `.gitkeep` to preserve structure

## Common Tasks
- **Add new feature experiment**: Copy `experiments/feature_name` to `experiments/{category}/{new_feature}`
- **Test TypeScript patterns**: Add to `playground/ts-tests`
- **Start a new book**: Duplicate the `docs/books/demo-book` structure and update manifests
- **Share a checklist**: Copy from `workflows/` and adapt inline; keep original as reference

## Tooling & Configuration
This repo uses Markdown for documentation and sketches. For code experiments:
- Check the main IDE repository for canonical linting, formatting, and TypeScript configurations
- When adding code (TypeScript, JavaScript, etc.), ensure it aligns with the main repo's toolchain
- Use `.gitkeep` to preserve empty experiment directories

---
Updated: January 10, 2026 | Scope: Full project structure and workflows
