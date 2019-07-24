# monorepo-open-api

<p>
This repository is monorepo concept for leverage the consistency power of git flow and automation pipeline.

It contains many related projects of KBANK-OPEN-API-Sandbox, but only one linter, test configuration, and CICD pipeline.

</p>

## The related modules

-   @open-api/api-gateway
-   [@open-api/react](https://github.com/mzget/markdown-for-open-api/wiki/open_api_portal)
-   @open-api/e2e-react
-   @open-api/components
- @open-api/ui_storybook

### Description
* **@open-api/api-gateway** is Backend for Frontend that dedicate serve for OPEN-API website. It provide Authentication, User information and Application information. This module write in Typescript and run on Node.js platform.

* **@open-api/react** is single page web application write in Typescript and use the power of React.

* **@open-api/e2e-react** is End to end test module write in Javascript and use the power of Cypress frontend test library.

* **@open-api/components** is React shared components.

* **@open-api/ui_storybook** A storybook for organize UI components.

## Architecture Overview

![OPEN-API-Portal](https://raw.githubusercontent.com/wiki/mzget/markdown-for-open-api/assets/KBANK-OPEN-API-Diagram.jpg)
