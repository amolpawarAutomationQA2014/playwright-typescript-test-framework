# Instructions

- Following Playwright test failed.
- Explain why, be concise, respect Playwright best practices.
- Provide a snippet of code with the fix, if possible.

# Test info

- Name: appointment.spec.ts >> Should able to make an appointment >> Fill make appointment form
- Location: tests/appointment.spec.ts:10:3

# Error details

```
Error: page.goto: Protocol error (Page.navigate): Cannot navigate to invalid URL
Call log:
  - navigating to "/", waiting until "load"

```

# Test source

```ts
  1  | import { Locator, Page, expect } from "@playwright/test";
  2  | import {log} from "../helpers/logger"
  3  | 
  4  | export class BasePage {
  5  |   constructor(protected readonly page: Page) {}
  6  | 
  7  |   async navigate(path = "/"): Promise<void> {
  8  |     await log("info", `Navigate to URL ${path}`);
> 9  |     await this.page.goto(path);
     |                     ^ Error: page.goto: Protocol error (Page.navigate): Cannot navigate to invalid URL
  10 |   }
  11 |   async click(locator: Locator): Promise<void> {
  12 |     await locator.click();
  13 |   }
  14 |   async fill(locator: Locator, value: string): Promise<void> {
  15 |     await locator.fill(value);
  16 |   }
  17 |   async selectDropdown(locator: Locator, value: string): Promise<void> {
  18 |     await locator.selectOption(value);
  19 |   }
  20 |   async checkCheckbox(locator: Locator): Promise<void> {
  21 |     await locator.check();
  22 |   }
  23 |   async uncheckCheckbox(locator: Locator): Promise<void> {
  24 |     await locator.uncheck();
  25 |   }
  26 |   async selectRadioButton(locator: Locator): Promise<void> {
  27 |     await locator.check();
  28 |   }
  29 |   async waitForVisible(locator: Locator): Promise<void> {
  30 |     await log("info", `wait for locator to be visible`);
  31 |     await locator.waitFor({ state: "visible" });
  32 |   }
  33 |   async getText(locator: Locator): Promise<string> {
  34 |     //Get the element's text → remove extra spaces → if there is no text, return an empty string.
  35 |     return (await locator.textContent())?.trim() ?? "";
  36 |   }
  37 |   async verifyVisible(locator: Locator): Promise<void> {
  38 |     await expect(locator).toBeVisible();
  39 |   }
  40 | }
  41 | 
```