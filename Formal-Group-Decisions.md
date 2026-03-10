# Group Dynamics 

## Decision-making
* Everyone has the right to make their voice heard.
* All decisions will be made with democratic voting.

## Communication
* The Discord group will be our main channel for communication.
* Everyone shares their phone number for emergency use.
* The group works together in-person at least once a week, if possible.

# Architectural Decisions

## Frameworks & Tech
* NextJS with Typescript.
* Tailwind CSS and ShadCN/UI for styling.
* Vitest for testing.
* Prettier.
* Zod for DTOs and data validation.
* Bcrypt for authentication/authorization
* Sentry for statistics and error logging.
* Next-intl for internationalization/localization.
* Playwright for acceptance testing.
* PostgreSQL hosted on Neon for persistence.

## Project Folder Structure
```
.
├── app
│   ├── [locale]
│   │   └── All pages.
│   └── api
│       └── All API endpoints.
├── components
│   ├── Global components like Footer, Header, etc.
│   └── ui
│       └── Installed ShadCN/UI Components.
├── i18n
│   └── Internationalization setup.
├── lib
│   ├── errors
│   │   └── Custom error classes.
│   ├── schemas
│   │   └── Custom DTOs.
│   ├── types
│   │   └── Custom TypeScript types.
│   └── Custom helper functions, etc.
├── messages
│   └── Translation files.
├── migration
│   └── Files related to database migration.
├── public
│   └── Static files such as images, etc.
├── server
│   └── services
│       └── Services for API endpoints.
└── tests
    ├── acceptance-tests
    │   └── Playwright UI tests.
    └── units
        └── Vitest unit tests.
```

## Database Structure
<img src="https://github.com/user-attachments/assets/26d4ccfe-fb73-4ab8-8d1f-a844e63fc9cb" width="100%" />

## Information & Management
* Github Repository for version control and collaboration.
   * All changes to default branch has to be made through pull requests with someone else's approval.
* Github Wiki for formal decisions and documentation.
* Github Projects for backlog management.
* Github Actions for CI/CD.
    * Unit testing
    * Deployment
    * Linting

## Implementation Guidelines 
* PascalCase for components and its files.
* CamelCase for other files.
* All files should be located in their corresponding folder.
* Unit tests should be written extensively for front-end, back-end, and its corresponding layers.
* Always destructure props in function signatures.
* Always use informative naming of variables, files, etc.
* Avoid using pure CSS in favor of Tailwind CSS unless necessary.
* Always use the `clsx` function for merging style classes.
* Always use Image, Link, etc, when necessary.
* Refrain from using generic data types such as `any`.
* Always use LF line endings and not CRLF.
* Format all code before pushing.
* Refrain from exceeding 180 characters on a single line.
* Always use the appropriate HTTP request methods.
* All database interactions should make use of transactions.
* All public definitions should be documented using TSDoc.
* All requests, errors, logs from frameworks, and other important information for traceability must be logged in a SQL database or similar.
* All back-end requests should have minimum logic, which should be abstracted into a service layer.
* All communication with back-end should be made with API:s that can be reused later for a mobile app.
* Front-end tasks are not considered complete until relevant acceptance tests are implemented.
* Back-end and front-end tasks are not considered complete until relevant unit tests are implemented.
* Custom error classes, data types, DTOs, and translations should be implemented where appropriate.
* Always add new environment variables to .env.example and never commit any secrets.
* DB clients must always be released after use.

## Misc
* Architecture will be monolithic.
* Application will be mainly CSR, and occasionally SSR.

## Layers
* Presentation layer
    * ReactJS/NextJS
    * Shows UI
    * Client-side data validation
    * Calling APIs
    * Error messages
* Application / Controller layer
    * NextJS
    * Route handlers
    * Request parsing
    * Data validation
    * Logging
    * Calls services
* Domain / Business layer
    * App logic
    * Database queries
* Persistence / Integration layer
    * PostgreSQL hosted on Neon.

# History
* [2026-01-20] The Discord group will be our main channel for communication.
* [2026-01-20] Everyone shares their phone number for emergency use.
* [2026-01-20] The group works together in-person at least once a week, if possible.
* [2026-01-20] Everyone has the right to make their voice heard.
* [2026-01-20] All decisions will be made with democratic voting.
* [2026-01-20] Github Repository will be used for version control and collaboration
* [2026-01-20] Github Wiki will be used to track formal decisions and to keep track of documentation.
* [2026-01-20] Github Projects will be used for backlog management.
* [2026-01-20] Github Actions will be used for CI/CD.
* [2026-01-20] Framework is decided to be NextJS using Typescript.
* [2026-01-20] Tailwind CSS and ShadCN/UI will be used for frontend styling.
* [2026-01-20] Vitest will be used for testing.
* [2026-01-20] All changes to default branch has to be made through pull requests with someone else's approval.
* [2026-01-20] PascalCase for components, classes, and files.
* [2026-01-20] Kebab-case for non-component files.
* [2026-01-20] All files should be located in their corresponding folder.
* [2026-01-20] Unit tests should be written extensively for front-end, back-end, and its corresponding layers.
* [2026-01-20] Always destructure props in function signatures.
* [2026-01-20] Always use informative naming of variables, files, etc.
* [2026-01-20] Avoid using pure CSS in favor of Tailwind CSS unless necessary.
* [2026-01-20] Always use the `clsx` function for merging style classes.
* [2026-01-20] Always use Image, Link, etc, when necessary.
* [2026-01-20] Refrain from using generic data types such as `any`.
* [2026-01-20] Always use LF line endings and not CRLF.
* [2026-01-20] Format all code before pushing.
* [2026-01-20] Refrain from exceeding 180 characters on a single line.
* [2026-01-20] CI/CD will handle unit testing, deployment, and linting.
* [2026-01-20] Always use the appropriate HTTP request methods.
* [2026-01-20] Prettier will be used for linting.
* [2026-01-20] Zod will be used for DTOs and data validation.
* [2026-01-20] Architecture will be monolithic.
* [2026-01-20] Application will be mainly SSR, and occasionally CSR.
* [2026-01-20] Defined initial layers architecture.
* [2026-01-20] All database interactions should make use of transactions.
* [2026-01-23] Argon2id & Auth.JS should be used for authentication/authorization.
* [2026-01-23] All public definitions should be documented using TSDoc.
* [2026-01-23] All requests, errors, logs from frameworks, and other important information for traceability must be logged in a SQL database or similar.
* [2026-01-23] Sentry will be used for statistics and error logging.
* [2026-01-23] Next-intl will be used for internationalization/localization.
* [2026-01-23] Playwright will be used for acceptance testing.
* [2026-01-23] All back-end requests should have minimum logic, which should be abstracted into a service layer.
* [2026-01-23] Updated layers architecture to include back-end services.
* [2026-01-23] Changed to application will be mainly CSR, and occasionally SSR.
* [2026-01-23] All communication with back-end should be made with API:s that can be reused later for a mobile app.
* [2026-01-28] Supabase is chosen for off-site hosting of our PostgreSQL database.
* [2026-01-28] Front-end tasks are not considered complete until relevant acceptance tests are implemented.
* [2026-01-28] Back-end and front-end tasks are not considered complete until relevant unit tests are implemented.
* [2026-02-01] Changed authentication/authorization library to Better Auth and scrypt.
* [2026-02-04] Changed authentication/authorization implementation to BCrypt.
* [2026-02-04] Defined initial project folder structure.
* [2026-02-04] Updated guidelines for when to use CamelCase and PascalCase.
* [2026-02-04] Custom error classes, data types, DTOs, and translations should be implemented where appropriate.
* [2026-02-04] Officially defined database structure.
* [2026-02-04] Supabase is replaced by Neon.
* [2026-03-09] Updated database schema.
* [2026-03-09] Always add new environment variables to .env.example and never commit any secrets.
* [2026-03-09] DB clients must always be released after use.
* [2026-03-09] Updated Project Folder Structure
