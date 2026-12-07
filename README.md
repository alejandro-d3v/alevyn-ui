# Alevyn UI

### Reusable Angular Component Library

**Build faster. Reuse smarter.**

A modular, scalable, and customizable component library built with **Angular 21** and **TypeScript Strict**.

<p align="center">
  <img src="https://img.shields.io/badge/Angular-21-DD0031?logo=angular&logoColor=white" alt="Angular 21" />
  <img src="https://img.shields.io/badge/TypeScript-Strict-3178C6?logo=typescript&logoColor=white" alt="TypeScript Strict" />
  <img src="https://img.shields.io/badge/Styles-SCSS-CC6699?logo=sass&logoColor=white" alt="SCSS" />
  <img src="https://img.shields.io/badge/License-MIT-green.svg" alt="MIT License" />
  <img src="https://img.shields.io/badge/Status-In%20Development-orange" alt="In Development" />
</p>

---

## Overview

**Alevyn UI** is a reusable component library built with Angular 21 and TypeScript Strict, designed to simplify and accelerate frontend development through modular, customizable, and independent components.

The project follows a **Design System + Component Library** approach, providing a consistent visual language, reusable UI elements, and a scalable architecture that can be integrated into multiple Angular applications.

Its main purpose is to develop components once and reuse them across different projects, reducing development time while maintaining code quality, consistency, and maintainability.

## Main Goals

- **Reusability:** Build components once and implement them across multiple applications.
- **Consistency:** Maintain a unified visual identity through design tokens, themes, and shared styles.
- **Scalability:** Support the continuous integration of new components, directives, pipes, and services.
- **Customization:** Allow applications to adapt components to their own visual requirements.
- **Maintainability:** Keep components independent, modular, and easy to understand.
- **Developer Experience:** Provide clear APIs, strict typing, and practical implementation examples.

## Technology Stack

| Technology | Purpose |
| --- | --- |
| Angular 21 | Frontend framework |
| TypeScript Strict | Type safety |
| Angular Signals | Reactive state management |
| Standalone Components | Modular architecture |
| SCSS | Component styling |
| Angular CDK | Accessibility and interaction primitives |
| Vitest | Unit testing |
| Storybook | Component documentation |
| ESLint | Code quality |
| Prettier | Code formatting |
| GitHub Actions | CI/CD |
| npm | Package distribution |

## Architecture

Alevyn UI follows a modular architecture organized by functional domains.

```text
alevyn-ui/
│
├── projects/
│   ├── showcase/                     # Demo application
│   │   └── src/
│   │       ├── app/
│   │       │   ├── pages/
│   │       │   ├── layouts/
│   │       │   └── app.routes.ts
│   │       └── styles.scss
│   │
│   └── alevyn-ui/                    # Main component library
│       ├── src/
│       │   ├── lib/
│       │   │   ├── primitives/
│       │   │   │   ├── button/
│       │   │   │   ├── input/
│       │   │   │   ├── icon/
│       │   │   │   └── typography/
│       │   │   │
│       │   │   ├── components/
│       │   │   │   ├── alert/
│       │   │   │   ├── badge/
│       │   │   │   ├── avatar/
│       │   │   │   ├── card/
│       │   │   │   ├── modal/
│       │   │   │   ├── dropdown/
│       │   │   │   ├── tooltip/
│       │   │   │   ├── tabs/
│       │   │   │   └── accordion/
│       │   │   │
│       │   │   ├── forms/
│       │   │   ├── data-display/
│       │   │   ├── navigation/
│       │   │   ├── layout/
│       │   │   ├── directives/
│       │   │   ├── pipes/
│       │   │   ├── services/
│       │   │   ├── models/
│       │   │   ├── tokens/
│       │   │   └── utils/
│       │   │
│       │   ├── styles/
│       │   └── public-api.ts
│       │
│       ├── ng-package.json
│       └── package.json
│
├── docs/                             # Additional documentation
├── .github/
│   └── workflows/                    # CI/CD workflows
│
├── angular.json
├── tsconfig.json
├── package.json
├── README.md
└── LICENSE
```

> The architecture may evolve as the library grows. Not all directories need to be implemented from the beginning.

## Component Categories

Alevyn UI organizes its components into functional categories.

### 1. Foundation & Design Tokens

The foundation of the visual system.

- Colors
- Typography
- Spacing
- Shadows
- Borders and Radius
- Breakpoints
- Z-index
- Animations
- Light and Dark Themes

### 2. Primitives

Basic building blocks used to create more complex components.

- Button
- Input
- Icon
- Label
- Link
- Checkbox
- Radio
- Switch
- Spinner
- Divider
- Typography

### 3. UI Components

Reusable components combining visual elements and interactions.

- Alert
- Badge
- Avatar
- Card
- Modal / Dialog
- Dropdown
- Tooltip
- Popover
- Tabs
- Accordion
- Toast

### 4. Forms

Components designed for forms and data collection.

- Form Field
- Textarea
- Select
- Multi Select
- Autocomplete
- Date Picker
- Date Range Picker
- Checkbox Group
- Radio Group
- File Upload
- Form Error

### 5. Data Display

Components for displaying and managing information.

- Data Table
- Pagination
- Sort Header
- Empty State
- Skeleton
- Progress Bar
- Progress Circle
- Timeline
- Tree View
- Statistic Card

### 6. Navigation

Reusable navigation elements.

- Breadcrumb
- Navbar
- Sidebar
- Menu
- Stepper
- Command Menu

### 7. Layout

Components for structuring application interfaces.

- Container
- Grid
- Flex
- Stack
- Spacer
- Divider
- Responsive Layout

## Development Principles

Every component should follow these architectural principles:

| Principle | Implementation |
| --- | --- |
| Architecture | Standalone Components |
| Reactivity | Angular Signals |
| Inputs | `input()` |
| Outputs | `output()` |
| Change Detection | OnPush |
| Typing | TypeScript Strict |
| Styling | SCSS + CSS Custom Properties |
| Accessibility | WCAG 2.2 AA as a target |
| Testing | Unit and Integration Tests |
| Documentation | Storybook |
| Dependencies | Minimal and controlled |

### TypeScript Strict

The project prioritizes strict typing and maintainable code.

Development guidelines:

- Avoid `any`.
- Prefer `unknown` when the type is not known.
- Define explicit interfaces and types.
- Use typed inputs and outputs.
- Prefer immutable data structures where appropriate.
- Avoid unnecessary type assertions.
- Keep components independent and reusable.

### Standalone Components

All UI components should be standalone and independently importable.

Example:

```typescript
import {
  ChangeDetectionStrategy,
  Component,
  input,
  output
} from '@angular/core';

export type ButtonVariant =
  | 'primary'
  | 'secondary'
  | 'outline'
  | 'ghost'
  | 'danger';

export type ButtonSize =
  | 'sm'
  | 'md'
  | 'lg';

@Component({
  selector: 'av-button',
  standalone: true,
  templateUrl: './button.component.html',
  styleUrl: './button.component.scss',
  changeDetection: ChangeDetectionStrategy.OnPush
})
export class ButtonComponent {
  variant = input<ButtonVariant>('primary');
  size = input<ButtonSize>('md');
  disabled = input<boolean>(false);
  loading = input<boolean>(false);

  clicked = output<void>();
}
```

The `av-` prefix is the proposed selector convention for Alevyn UI.

## Design System & Theming

Alevyn UI uses design tokens and CSS Custom Properties to maintain a consistent and customizable visual system.

Example:

```scss
:root {
  --av-color-primary: #6366f1;
  --av-color-secondary: #64748b;

  --av-color-success: #16a34a;
  --av-color-danger: #dc2626;
  --av-color-warning: #f59e0b;

  --av-spacing-xs: 0.25rem;
  --av-spacing-sm: 0.5rem;
  --av-spacing-md: 1rem;
  --av-spacing-lg: 1.5rem;
  --av-spacing-xl: 2rem;

  --av-radius-sm: 0.25rem;
  --av-radius-md: 0.5rem;
  --av-radius-lg: 0.75rem;
}
```

### Planned Theme Capabilities

- Light Theme
- Dark Theme
- Custom Themes
- Responsive Design
- Configurable Spacing
- Custom Color Palettes
- Reduced Motion Preferences

Applications consuming the library should be able to customize its appearance without modifying the internal component implementation.

## Getting Started

### Prerequisites

Before getting started, make sure you have installed:

- Node.js (compatible with your Angular CLI version).
- npm.
- Angular CLI 21.
- Git.

### Installation

Clone the repository:

```bash
git clone https://github.com/YOUR_USERNAME/alevyn-ui.git
cd alevyn-ui
```

Install dependencies:

```bash
npm install
```

### Project Setup

Create the Angular workspace:

```bash
npx @angular/cli@21 new alevyn-ui \
  --no-create-application \
  --package-manager=npm \
  --strict \
  --style=scss
```

Generate the component library:

```bash
ng generate library alevyn-ui --prefix=av
```

Generate the showcase application:

```bash
ng generate application showcase --style=scss --routing=true
```

### Development

Build the library:

```bash
ng build alevyn-ui
```

Run the showcase application:

```bash
ng serve showcase
```

Run unit tests:

```bash
ng test alevyn-ui
```

## Using Components

Components are designed to be imported individually into standalone Angular applications.

Example:

```typescript
import { Component } from '@angular/core';
import { ButtonComponent } from 'alevyn-ui';

@Component({
  selector: 'app-example',
  standalone: true,
  imports: [ButtonComponent],
  template: `
    <av-button variant="primary" size="lg">
      Get started
    </av-button>
  `
})
export class ExampleComponent {}
```

> The import name and installation instructions will be updated when the npm package is published.

## Roadmap

Alevyn UI will be developed incrementally, prioritizing the foundation and the most frequently used components.

### Phase 1 — Foundation

- [ ] Angular workspace configuration
- [ ] TypeScript Strict
- [ ] Design Tokens
- [ ] Colors and Typography
- [ ] Light and Dark Themes

### Phase 2 — Core Components

- [ ] Button
- [ ] Input
- [ ] Icon
- [ ] Label
- [ ] Badge
- [ ] Card
- [ ] Avatar
- [ ] Spinner
- [ ] Divider

### Phase 3 — Interactive Components

- [ ] Modal / Dialog
- [ ] Dropdown
- [ ] Tooltip
- [ ] Popover
- [ ] Tabs
- [ ] Accordion
- [ ] Toast

### Phase 4 — Forms

- [ ] Select
- [ ] Multi Select
- [ ] Date Picker
- [ ] Checkbox
- [ ] Radio
- [ ] Switch
- [ ] File Upload
- [ ] Form Field

### Phase 5 — Advanced Components

- [ ] Data Table
- [ ] Pagination
- [ ] Tree View
- [ ] Stepper
- [ ] Sidebar
- [ ] Breadcrumb
- [ ] Timeline

### Phase 6 — Documentation & Distribution

- [ ] Storybook
- [ ] Component Documentation
- [ ] Unit and Integration Tests
- [ ] Semantic Versioning
- [ ] GitHub Actions
- [ ] npm Publication

## Contributing

Contributions, suggestions, and improvements are welcome.

If you want to contribute:

1. Fork the repository.
2. Create a new branch for your changes.
3. Implement your component or improvement.
4. Add appropriate tests and documentation.
5. Submit a Pull Request.

Please keep the architecture, naming conventions, and TypeScript Strict guidelines consistent with the rest of the project.

## License

Alevyn UI is distributed under the **MIT License**.

You are free to use, copy, modify, and distribute this project, including for personal and commercial purposes, subject to the terms of the license.

See the [LICENSE](LICENSE) file for more information.

---

<p align="center">
  <strong>Alevyn UI</strong>
  <br />
  Build faster. Reuse smarter.
  <br />
  <sub>Made with Angular + TypeScript</sub>
</p>
