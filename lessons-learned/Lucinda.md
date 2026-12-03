# What I've Learned

## Test structure-- Would like to discuss this some more. 

- `test` and `test.describe` to group tests, and `test.beforeEach` to open the landing page before every test.
- Playwright's built-in `page` fixture.

## Locators & Assertions

In my project I haven't used all the locators or assertions, and I believe I would benefit from using all of them to get comfortable. While coding, I used the Playwright docs to help me find the best assertions and locators:

- Assertions: https://playwright.dev/docs/test-assertions
- Locators: https://playwright.dev/docs/locators

I learned that you can find elements using CSS selectors with `page.locator()`, which targets the HTML directly, as shown below.

| Type  | Syntax   | Example                                |
|-------|----------|----------------------------------------|
| ID    | `#id`    | `page.locator("#submit")`              |
| Class | `.class` | `page.locator(".contactTableBodyRow")` |

You can also find elements using the accessibility tree with `getByRole`. With this locator you give the **role** of the element and, optionally, its **name**. The name isn't required, but adding it is recommended because it narrows the search down to one element. For example, below `heading` is the role and `Contact List App` is the name:

```ts
await expect(page.getByRole("heading", { name: "Contact List App" })).toBeVisible();
```

Other user-facing locators are listed below. These don't all use the accessibility tree: some read visible text or HTML attributes instead.

| Locator            | Finds by                              | Example                                |
|--------------------|---------------------------------------|----------------------------------------|
| `getByLabel`       | The `<label>` text linked to an input | `page.getByLabel("First Name:")`       |
| `getByPlaceholder` | The grey hint text inside an input    | `page.getByPlaceholder("Email")`       |
| `getByText`        | Visible text                          | `page.getByText("Add a New Contact")`  |
| `getByAltText`     | An image's `alt` text                 | `page.getByAltText("Company logo")`    |
| `getByTitle`       | The `title` attribute (tooltip)       | `page.getByTitle("Delete contact")`    |
| `getByTestId`      | A `data-testid` attribute             | `page.getByTestId("submit-btn")`       |

Identifying the locator is the first part of the process. Once the element is found, I can specify the user action, such as clicking an item or filling in an input field. Along with this, assertions are used for confirmation: they check that an action worked, and that the next element appears as it should after the action. Each element is either **acted on** or **checked**, as shown below.

- **Act on it** (actions): do what a user would do
  - `.click()` – click a button or link
  - `.fill("text")` – type into a textbox (it clears the field first)
  - `.check()` / `.selectOption()` – tick a checkbox or pick from a dropdown
- **Check it** (assertions): confirm the page is in the state I expect
  - `toBeVisible()` – the element is on the screen
  - `toHaveValue("...")` – a textbox contains the right value
  - `toHaveText("...")` – an element shows the right text

## Reusable helper functions

For this I learned how to write my own functions.

A function is a defined process with certain steps that can be run with a single line of code, to carry out larger actions with one or more steps. In this project I created functions for signing up, logging in, logging out and adding a contact. These are things that are called many times when running automation, and the functions saved me from writing out all the steps every time.

These functions are a first step towards the Page Object Model. In the Page Object Model, each page's locators and actions are moved into their own class (for example a `LoginPage` class), and the functions become **methods** of that class.

> **To discuss further:** I'd like to understand how to log in once and reuse that session before running tests (including API tests). I've learned that in Playwright this is done with a setup project and `storageState`, rather than with the Page Object Model itself.

## Test data

- `Date.now()` gives each sign-up a unique email, so the test can run again and again.
- The `@faker-js/faker` library generates random names, emails and addresses.

## Parameterization

With this I learned how to write a function by defining the parameters that are required to complete a form. For example, a sign-up form would always need a name, surname, cellphone number and ID number. When writing the function below, I define these parameters as required, and I provide the values every time the function is called. That way I don't hard-code any details inside the function. This is best practice for testing with multiple data sets.

```ts
async function signupParameterized(page: Page, name: string, surname: string, cellphone: string, idNumber: string)
```

This function has five parameters: `page` plus the four form values.

In the example above, `page: Page` is passed in. I still don't understand this very well, or why we imported the elements below at the top of the code, and I would like more clarity on it:

```ts
import { test, expect } from "@playwright/test";
import { Page } from "@playwright/test";
import { faker } from "@faker-js/faker";
```

## Variables

In my project I used variables that work differently from what I learned before in .NET. Below are the two I learned about:

- `const` – a variable that can't be reassigned after it's given a value. I used `const` for all my variables.
- `let` – a variable whose value can change later. I learned about it but didn't need it in this project.

Note: C# also has `const` and `var`, but they mean different things there. In JavaScript/TypeScript, `var` is the old way to declare variables and should be avoided.

## If and else statements

I also briefly touched on `if` and `else` statements.

```ts
// A function that covers both positive (successful login) and negative (failed login) scenarios.
// isValid has a default value of true (successful login); pass false to test a failed login.
async function passloginandfailParameterized(page: Page, emailaddress: string, password: string, isValid: boolean = true)
```

With the function above, you need to pass `false` for the boolean in order to run the failed login test. We only briefly touched on these items, and I believe I need to practise them some more.

## Other big lesson learned: homework

Almost every week I did not get around to doing my homework, and after going on holiday I felt like I had lost touch with everything I had learned. Looking at my project tonight, I believe that making more notes would help me refresh my memory better.