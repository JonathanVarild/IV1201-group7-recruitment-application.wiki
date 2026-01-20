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
* PascalCase for components, classes, and files.
* Kebab-case for non-component files.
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

## Misc
* Architecture will be monolithic.
* Application will be mainly SSR, and occasionally CSR.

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
* Domain / Business layer
    * App logic
* Persistence / Integration layer
    * PostgreSQL

# History
* [20/01/2026] Github Repository will be used for version control and collaboration
* [20/01/2026] Github Wiki will be used to track formal decisions and to keep track of documentation.
* [20/01/2026] Github Projects will be used for backlog management.
* [20/01/2026] Github Actions will be used for CI/CD.
* [20/01/2026] Framework is decided to be NextJS using Typescript.
* [20/01/2026] Tailwind CSS and ShadCN/UI will be used for frontend styling.
* [20/01/2026] Vitest will be used for testing.
* [20/01/2026] All changes to default branch has to be made through pull requests with someone else's approval.
* [20/01/2026] PascalCase for components, classes, and files.
* [20/01/2026] Kebab-case for non-component files.
* [20/01/2026] All files should be located in their corresponding folder.
* [20/01/2026] Unit tests should be written extensively for front-end, back-end, and its corresponding layers.
* [20/01/2026] Always destructure props in function signatures.
* [20/01/2026] Always use informative naming of variables, files, etc.
* [20/01/2026] Avoid using pure CSS in favor of Tailwind CSS unless necessary.
* [20/01/2026] Always use the `clsx` function for merging style classes.
* [20/01/2026] Always use Image, Link, etc, when necessary.
* [20/01/2026] Refrain from using generic data types such as `any`.
* [20/01/2026] Always use LF line endings and not CRLF.
* [20/01/2026] Format all code before pushing.
* [20/01/2026] Refrain from exceeding 180 characters on a single line.
* [20/01/2026] CI/CD will handle unit testing, deployment, and linting.
* [20/01/2026] Always use the appropriate HTTP request methods.
* [20/01/2026] Prettier will be used for linting.
* [20/01/2026] Zod will be used for DTOs and data validation.
* [20/01/2026] Architecture will be monolithic.
* [20/01/2026] Application will be mainly SSR, and occasionally CSR.
* [20/01/2026] Defined initial layers architecture.
* [20/01/2026] All database interactions should make use of transactions.
* [20/01/2026] The Discord group will be our main channel for communication.
* [20/01/2026] Everyone shares their phone number for emergency use.
* [20/01/2026] The group works together in-person at least once a week, if possible.
* [20/01/2026] Everyone has the right to make their voice heard.
* [20/01/2026] All decisions will be made with democratic voting.