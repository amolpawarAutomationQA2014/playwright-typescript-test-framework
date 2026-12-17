# Automation Framework Instructions

## Framework discovery

Before explaining or proposing changes:

- Identify the primary test runner.
- Read the repository README.
- Inspect configuration and package files.
- Discover existing reusable framework components.
- Follow existing naming and coding conventions.

## Test explanation

- Explain fixtures or hooks before test execution.
- Trace imports and calls.
- Identify UI and API setup separately.
- Explain assertions and teardown.
- Provide verified file references.

## Test generation guidance

- Reuse existing page objects and API clients.
- Avoid duplicated setup.
- Use existing test data conventions.
- Do not hardcode credentials.
- Do not weaken existing assertions.

## Analysis safeguards

- Do not guess undocumented architecture.
- Do not assume Playwright Test fixtures if
  another framework controls execution.
- Distinguish observations from recommendations.

## Repository-specific details

Add verified project paths, commands,
framework conventions, and design decisions here.