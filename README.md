# laaCAD

yes, I want to recreate simple AutoCAD clone, using SvelteKit/TypeScript.

visit the [`development`](https://github.com/Laaouatni/laaCAD/tree/development) branch for the beta code (not complete, is work in progress)

```mermaid
%%{init: {'theme':'neutral'}}%%
gitGraph
    commit id:"initial commit"
    
    branch development
    checkout development
        commit id: "foo"
        commit id: "bar"
        commit id: "x"
    
    checkout main
        commit id:"update README.md"
    checkout development
        commit id: "y"
        commit id: "z"
    checkout main
    merge development
```

------

# laaCAD

> **laaCAD is not a usable CAD program.** It is an unfinished SvelteKit experiment in which I tried to build a small, AutoCAD-inspired drawing interface. Its lasting value is the technical learning recorded in the code and commit history: designing a typed geometry model, rendering it as responsive SVG, translating pointer coordinates, and working through reactivity and interaction bugs.

The name describes the original ambition, not the current feature set. Treat this repository as a learning project and prototype, not as engineering or drafting software.

## What the prototype does

The app has a small in-memory model with two example projects. You can switch between projects and add a line or a circle to the selected project. The shapes are rendered as SVG, with interaction handles used to select and move them; a handle highlights when selected. Lines have separate handles for their start and end points, while circles have a handle at their center. A bottom bar displays the selected geometry's position.

The drawing area derives an SVG `viewBox` from the geometry coordinates so the rendered content can adapt to its bounds. Pointer positions are converted from screen coordinates into SVG coordinates with the inverse screen transformation matrix. The interaction code also brings mouse and touch event handling together in shared helpers.

These are basic experiments, not a complete editing workflow. The app does not save drawings to disk or export a CAD file.

## What I learned here

The source and commit history show the project evolving through concrete problems rather than a finished product being implemented all at once:

- **Modeling geometry with TypeScript:** I experimented with a JSON-like project structure, then developed types for projects, defaults, groups, elements, geometry, positions and properties. Conditional types represent shape-specific data: for example, a line has start/end positions, while a circle has a center and radius.
- **Rendering data recursively:** Geometry records are mapped to SVG components through a small component registry. Groups are rendered recursively, separating the stored geometry data from the Svelte components that display it.
- **Building a responsive SVG canvas:** I worked through `viewBox`, viewport sizing, negative coordinates, origin placement and stroke thickness. The canvas uses SVG rather than trying to position every shape directly in page pixels.
- **Converting input coordinates:** Dragging exposed the difference between browser screen coordinates and drawing coordinates. The code uses `createSVGPoint()`, `getScreenCTM()` and its inverse to transform pointer locations into the SVG coordinate system.
- **Handling reactive state:** Updating nested project data raised questions about Svelte stores, parent/child updates and infinite loops. The commits preserve several intermediate attempts, followed by refactors to make the event and state logic more manageable.
- **Making interactions reusable:** Mouse and touch handling was progressively consolidated into shared event actions, while selection and movement logic was split into smaller helpers.
- **Revisiting abstractions:** The history includes experiments with classes and more elaborate types, then decisions to simplify when they added complexity without helping the current prototype. This is part of the project's learning value, not wasted history.

## Current scope and limitations

The checked-in prototype is deliberately small:

- The supported geometry types are **lines and circles**.
- The project data model includes groups, but the interface does not provide a complete group-editing workflow.
- There are no CAD-specific tools such as dimensions, snapping, constraints, layers, precision input, undo/redo or file import/export.
- Project data lives in a Svelte store in the running app; there is no persistence layer.
- The sample projects start empty, and adding a shape uses hard-coded starter coordinates and sizes.
- The repository does not implement AutoCAD compatibility or produce a CAD interchange format.

The code is a snapshot of an unfinished experiment. Some commit messages explicitly record incomplete tests, awkward intermediate logic and bugs being investigated; the history should not be read as a claim that every interaction is production-ready.

## Technology

- SvelteKit and Svelte
- TypeScript
- SVG
- Tailwind CSS
- pnpm

The app is in [`app/`](app/). Its component, data, logic and type modules live under `app/src/lib/`, with aliases configured in `app/svelte.config.js`.

## Run locally

From the app directory:

```bash
cd app
pnpm install
pnpm dev
```

Useful checks and build commands:

```bash
pnpm check
pnpm build
```

`pnpm check` runs Svelte's TypeScript and component checks; `pnpm build` creates a production build. Deployment may require a SvelteKit adapter appropriate to the target platform.

## Commit history: how the experiment developed

The commits are most useful when read as phases of exploration:

1. **Project and data-model exploration (December 17–23, 2023):** The work began with the project structure and JSON representation. I explored how to model geometry and rotation, how TypeScript types should mirror that data, and whether classes were needed. The direction settled on changing typed data directly and adding abstractions only when a real pattern appeared.
2. **First rendering pipeline (December 23–26):** The initial CAD components and app store were added, followed by recursive reading of the data and rendering SVG lines and circles. Much of this phase was about making `viewBox` and sizing work, including negative values, responsive display and the drawing origin. Research and testing against real CAD software also led me to drop points from the immediate scope.
3. **Nested reactivity and state bugs (December 27–28):** Updating nested data through Svelte stores proved harder than expected. Commits preserve a saved attempt, a parent/child update that caused an infinite loop, a temporary workaround, a failed module-context experiment, and subsequent refactoring of the update and event logic.
4. **Selection and dragging (December 29–31):** The project moved from static shapes toward interactive ones. After an unsuccessful first drag attempt, SVG coordinate transforms helped make line movement work. Handles were added for line endpoints and circles; mouse and touch events were then consolidated and the component tree reorganized.
5. **Types, helpers and project controls (January 2–6, 2024):** The type system was simplified after some advanced typing proved unnecessary. The app gained project navigation, shape-creation buttons and a coordinate display, alongside more helper functions and further file-structure cleanup. The coordinate bar began as a circle-only experiment.
6. **Development branch merged into `main` (January 18, 2024):** The development work was merged through pull request #1. The repository's current `main` branch contains that prototype; the old README's description of `development` as separate beta code is no longer an accurate summary of the branch history.

The intermediate commits matter: they show how I approached problems, tested ideas, recognized over-complication and refactored after learning more. That process is the strongest reason to keep this project documented.
