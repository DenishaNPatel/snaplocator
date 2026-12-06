# SnapLocator

**SnapLocator** is a free Chrome DevTools extension that helps automation testers generate reliable web element locators directly from a webpage.

It supports multiple automation frameworks, including Playwright, Selenium, Cypress, WebdriverIO, and Robot Framework. It helps testers identify, validate, and export locators without manually inspecting HTML attributes.

**Live Website:** [https://snaplocator.com](https://snaplocator.com)

![Free Forever](https://img.shields.io/badge/Free-Forever-10b981)
![Version](https://img.shields.io/badge/version-0.8.0-emerald)

---

## Features Overview

SnapLocator provides a collection of tools to simplify locator identification and test automation development.

- Generate locators for multiple automation frameworks.
- View live locator match counts.
- Evaluate locator stability and reliability.
- Generate XPath and CSS selectors.
- Support Selenium 4 relative locators.
- Generate reusable locator patterns.
- Create self-healing locator chains.
- Record user interactions and generate automation scripts.
- Export page elements and generate Page Object classes.
- Inspect elements inside Shadow DOMs and iframes.

## Supported Automation Frameworks

| Framework | Supported Languages |
|---|---|
| Playwright | JavaScript, TypeScript, Python, Java |
| Selenium | Java, Python |
| Cypress | JavaScript |
| WebdriverIO | JavaScript |
| Robot Framework | Robot syntax |

## Project Architecture

SnapLocator consists of two main components:

1. **Chrome Extension:** Responsible for inspecting webpage elements, generating locators, recording actions, and providing the DevTools interface.
2. **Website:** A React-based website used to present the product and host extension downloads.

### Locator Generation Workflow

1. Select an element from the webpage using Chrome DevTools.
2. SnapLocator reads the selected element's DOM information.
3. The locator engine generates possible CSS and XPath selectors.
4. Generated locators are evaluated for uniqueness and stability.
5. The extension ranks the available locators.
6. Copy, highlight, test, or export the generated locator.

## Project Structure

```text
snaplocator/
│
├── extension/
│   ├── src/
│   │   ├── devtools/
│   │   ├── panel/
│   │   │   ├── components/
│   │   │   ├── hooks/
│   │   │   └── lib/
│   │   │       ├── locators/
│   │   │       ├── export/
│   │   │       ├── recorder/
│   │   │       ├── testdata/
│   │   │       ├── pom/
│   │   │       └── messaging/
│   │   │
│   │   ├── content/
│   │   └── background/
│   │
│   ├── public/
│   └── scripts/
│
└── website/
    ├── src/
    └── public/
        └── downloads/
```

### Directory Description

| Directory | Description |
|---|---|
| `extension/src/devtools` | Chrome DevTools integration |
| `extension/src/panel` | React-based extension interface |
| `extension/src/content` | Element selection, DOM freeze, and recording functionality |
| `extension/src/background` | Background service worker and message handling |
| `extension/src/panel/lib/locators` | Locator generation engine |
| `extension/src/panel/lib/recorder` | Automation action recording |
| `extension/src/panel/lib/testdata` | Test data generation |
| `extension/src/panel/lib/pom` | Page Object Model generation |
| `website` | Product website built using Vite and React |

---

## Installation and Setup

### Prerequisites

Before setting up the project, ensure you have:

- Google Chrome browser
- Node.js and npm
- Git
- A code editor such as VS Code

### 1. Clone the Repository

```bash
git clone https://github.com/DenishaNPatel/snaplocator
```

Navigate to the project directory:

```bash
cd snaplocator
```

### 2. Set Up the Chrome Extension

Navigate to the extension directory:

```bash
cd extension
```

Install dependencies:

```bash
npm install
```

Build the extension:

```bash
npm run build
```

Package the extension:

```bash
npm run package
```

The build output will be available in:

```text
extension/dist/
```

### 3. Load the Extension in Chrome

1. Open Google Chrome.
2. Navigate to `chrome://extensions`.
3. Enable **Developer Mode**.
4. Click **Load unpacked**.
5. Select the `extension/dist/` directory.
6. Open any webpage.
7. Press F12 to open Chrome DevTools.
8. Select the SnapLocator tab.

You can now start generating locators from webpage elements.

### 4. Set Up the Website

Navigate to the website directory:

```bash
cd website
```

Install dependencies:

```bash
npm install
```

Start the development server:

```bash
npm run dev
```

The website will be available at:

```text
http://localhost:5173
```

To create a production build:

```bash
npm run build
```

---

## Detailed Features

### 1. Locator Generation

- Supports nine automation framework and language combinations.
- Generates CSS selectors and XPath locators.
- Provides locator stability ratings: Best, Good, OK, and Fragile.
- Generates parameterized locator patterns.
- Supports XPath axes such as ancestor, following, preceding, sibling, and parent.
- Supports Selenium 4 relative locators.
- Provides self-healing locator fallbacks.
- Identifies potentially unstable locators.
- Supports Shadow DOM and iframe elements.

### 2. Element Inspection

- Select elements directly from the webpage.
- Highlight selected elements.
- Generate locators using the element picker.
- Test CSS and XPath locators.
- View live element match counts.
- Suggest element attributes while entering locators.

### 3. Action Recorder

Records user interactions such as:

- Click
- Fill
- Select
- Press

The recorded actions can be converted into automation test scripts for supported frameworks.

### 4. DOM Freeze

Temporarily pauses DOM mutations to make it easier to inspect dynamic elements, hover menus, and other changing webpage components.

### 5. Test Data Generator

Generates test data for 19 field types, including realistic, edge-case, and invalid test data.

### 6. Page-Wide Locator Export

Scans interactive webpage elements and exports their locator information into a Markdown document.

### 7. Page Object Model Generator

Allows users to collect generated locators and create reusable Page Object Model classes.

### 8. Locator History

Maintains a history of the last 50 selected elements across sessions.

### 9. Configurable Test ID Attributes

Supports different test ID attributes, including:

- `data-testid`
- `data-qa`
- `data-cy`
- Custom attributes

---

## Chrome Extension Interfaces

SnapLocator can be accessed through three interfaces:

1. **DevTools Panel:** Provides a dedicated workspace for locator generation.
2. **Elements Sidebar:** Integrates with Chrome DevTools alongside Styles, Computed, and Layout.
3. **Chrome Side Panel:** Allows users to access SnapLocator without opening DevTools.

---

## Privacy and Security

SnapLocator is designed with user privacy in mind.

- No telemetry collection.
- No analytics tracking.
- No remote API calls from the extension.
- Extension settings are stored using Chrome Storage Sync.
- The website does not use analytics, cookies, or third-party scripts.

The extension requests the following Chrome permissions:

- `activeTab`
- `scripting`
- `storage`
- `contextMenus`
- `sidePanel`

---

## Contributing

Contributions and suggestions are welcome.

If you would like to improve SnapLocator:

1. Fork the repository.
2. Create a new branch for your changes.
3. Implement and test your changes.
4. Commit and push your changes.
5. Submit a Pull Request for review.

---

**SnapLocator – Simplifying Web Element Identification for Automation Testing.**