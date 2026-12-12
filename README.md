
<div align="center">

# 🎭 Swag Labs — Playwright Test Automation

### End-to-End Testing · Playwright · TypeScript

**WEB AUTOMATION · E-COMMERCE TESTING · QUALITY ASSURANCE**

*Automating a complete e-commerce purchasing workflow through browser interactions, functional assertions, and end-to-end validation.*

### 🛠️ Technologies & Tools

![Playwright](https://img.shields.io/badge/Playwright-2EAD33?style=for-the-badge&logo=playwright&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=for-the-badge&logo=nodedotjs&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white)
![GitHub](https://img.shields.io/badge/GitHub-24292F?style=for-the-badge&logo=github&logoColor=white)

---

`LOGIN` → `SELECT PRODUCTS` → `CART` → `CHECKOUT` → `VALIDATE`

</div>

---

## 📖 About the Project

This repository contains an automated end-to-end test for [SauceDemo](https://www.saucedemo.com/), a demonstration e-commerce application.

The project uses **Playwright and TypeScript** to automate a purchasing workflow, from user authentication to order confirmation.

The implementation demonstrates browser automation, element locators, user interactions, and functional assertions using the Playwright Test framework.

The objective is to exercise a complete user journey and verify that the application reaches the expected checkout confirmation state.

---

## 🎯 Test Objectives

The automated scenario covers the following operations:

- 🔐 Authenticate using a demonstration account.
- ✅ Verify that the product catalog is displayed.
- 📦 Add three products to the shopping cart.
- 🛒 Open the shopping cart.
- 💳 Start the checkout process.
- 📝 Enter demonstration customer information.
- 🔄 Continue to the order overview.
- ✅ Complete the checkout.
- 🔍 Validate the order confirmation message.

**Expected result:** The application displays the message `Thank you for your order!` after checkout.

The repository currently contains one active end-to-end test scenario. It does not provide comprehensive application coverage.

---

## 🧩 Project Structure

```text
Teste-Automatizado-Playwright/
└── tests/
    ├── example.spec.ts
    └── login.spec.ts
```

### Main Files

| File | Description |
|---|---|
| `tests/login.spec.ts` | Active end-to-end test covering login, product selection, and checkout |
| `tests/example.spec.ts` | Commented-out Playwright documentation example |

The main test file also contains a commented-out product-name validation scenario.

Commented-out tests are not executed by the Playwright test runner.

The supplied repository does not include a Node.js package manifest or Playwright configuration file.

---

## ⚙️ Prerequisites

The project requires:

- Node.js and npm
- Playwright Test
- TypeScript support provided by Playwright
- A browser supported by Playwright
- Git (optional, for cloning the repository)

Official resources:

- [Playwright Documentation](https://playwright.dev/docs/intro)
- [Node.js](https://nodejs.org/)
- [TypeScript](https://www.typescriptlang.org/)

Verify the local installation:

```bash
node --version
npm --version
```

---

## 🚀 Installation & Setup

### 1. Clone the Repository

```bash
git clone https://github.com/bonnamainmichelle/Teste-Automatizado-Playwright.git
```

Navigate to the project directory:

```bash
cd Teste-Automatizado-Playwright
```

### 2. Initialize the Node.js Project

The supplied repository does not contain a `package.json` file.

Create one locally:

```bash
npm init -y
```

### 3. Install Playwright Test

```bash
npm install --save-dev @playwright/test
```

Install the Chromium browser used by the test runner:

```bash
npx playwright install chromium
```

Depending on the operating system, additional browser dependencies may be required.

See the official [Playwright installation guide](https://playwright.dev/docs/intro) for details.

---

## ▶️ Running the Tests

### Headless Execution

Run the active test specification:

```bash
npx playwright test tests/login.spec.ts --project=chromium
```

**Note:** The command above assumes a configured Playwright project named `chromium`. The supplied repository does not contain that configuration.

For a minimal setup without a named project, run:

```bash
npx playwright test tests/login.spec.ts --browser=chromium
```

### Headed Execution

To observe the browser interactions:

```bash
npx playwright test tests/login.spec.ts --browser=chromium --headed
```

### Debug Mode

To investigate execution behavior:

```bash
npx playwright test tests/login.spec.ts --browser=chromium --debug
```

These commands describe the intended local execution workflow.

The repository has not been validated against a specific current Node.js or Playwright release. Compatibility adjustments may be necessary.

---

## 🧪 Automated Test Scenario

### Test: Successful Purchase Workflow

| Step | Action | Validation |
|---|---|---|
| 1 | Open SauceDemo | Verify the page title |
| 2 | Enter demonstration credentials | Submit login form |
| 3 | Access the product catalog | Verify the `Products` heading |
| 4 | Add three products | Perform add-to-cart interactions |
| 5 | Open the shopping cart | Navigate to the cart |
| 6 | Start checkout | Open customer information form |
| 7 | Enter customer information | Submit checkout details |
| 8 | Continue to order overview | Proceed to order completion |
| 9 | Finish checkout | Submit the order |
| 10 | Check confirmation | Verify the confirmation message |

### Products Selected

The current scenario adds:

- Sauce Labs Backpack
- Test.allTheThings() T-Shirt (Red)
- Sauce Labs Onesie

### Authentication

The implementation uses SauceDemo's demonstration account:

```text
Username: standard_user
Password: secret_sauce
```

These credentials are provided for the public demonstration application and are not production credentials.

### Checkout Data

The scenario uses demonstration customer information.

No real customer or payment information is required.

---

## ✅ Assertions & Validation

The automated test includes three primary validations.

### 1. Page Title

```typescript
await expect(await page.title()).toBe('Swag Labs');
```

Verifies the browser page title.

### 2. Product Catalog

```typescript
const productTitle = page.locator(
  '.header_secondary_container > span'
);

await expect(productTitle).toHaveText('Products');
```

Verifies that the expected product catalog heading is displayed after authentication.

### 3. Order Confirmation

```typescript
const confirmation = page.locator('.complete-header');

await expect(confirmation).toContainText(
  'Thank you for your order!'
);
```

Verifies that the checkout reaches the expected confirmation state.

**Coverage limitation:** The current implementation does not independently assert shopping cart contents, product quantities, order totals, or individual checkout field values.

---

## 📊 Test Results & Reporting

Playwright Test provides execution output through its command-line runner.

After running the test, a local HTML report may be available depending on the reporter configuration.

A typical command to open a generated HTML report is:

```bash
npx playwright show-report
```

This command requires a previously generated HTML report.

The supplied repository does not include committed test reports, execution screenshots, or CI/CD evidence.

A successful execution should not be assumed until the test has been run and validated in the target environment.

---

## 🏗️ Test Automation Approach

The implementation uses the following Playwright capabilities:

| Capability | Implementation |
|---|---|
| **Browser Automation** | Playwright browser interaction API |
| **Test Runner** | Playwright Test |
| **Programming Language** | TypeScript |
| **Element Selection** | CSS selectors and `data-test` attributes |
| **User Interaction** | `fill()` and `click()` |
| **Assertions** | Playwright `expect()` |
| **Workflow Validation** | Authentication through checkout confirmation |

The current implementation uses a single sequential end-to-end scenario.

It does not yet implement Page Object Model abstractions, shared test fixtures, or reusable authentication helpers.

---

## 🔍 Known Limitations

The current implementation has several limitations:

- The repository does not include `package.json` or `playwright.config.ts`.
- Only one automated test scenario is active.
- Demonstration credentials and checkout information are defined directly in the test.
- Some selectors depend on the current SauceDemo interface.
- Shopping cart quantities and totals are not explicitly validated.
- Additional test scenarios exist only as commented-out code.
- The repository does not contain a CI/CD pipeline.
- No automated execution evidence is included in the supplied project.

These limitations describe the existing implementation and help identify opportunities for technical improvement.

---

## 📈 Potential Improvements

Future enhancements may include:

- Introducing a documented and reproducible project configuration.
- Separating login and checkout responsibilities into reusable components.
- Implementing Page Object Model where appropriate.
- Creating independent tests for authentication, cart behavior, and checkout.
- Adding positive and negative test scenarios.
- Improving test data management.
- Adding explicit assertions for products, quantities, and totals.
- Configuring HTML reports, screenshots, and traces for failed tests.
- Integrating automated execution with GitHub Actions.
- Improving maintainability through code formatting and linting.

These items represent potential enhancements and are not currently implemented.

---

## 🔒 Security & Test Data

This project uses a public demonstration application intended for software testing practice.

The automated scenario does not require real customer information.

For future development:

- Avoid committing private credentials.
- Use environment variables or secure CI/CD secrets when appropriate.
- Keep production data out of public repositories.
- Perform automated testing only against systems where testing is authorized.

---

## 👩‍💻 Author

**Michelle Bonnamain**

QA Automation Engineer · Software Quality Engineering

**GitHub:** [bonnamainmichelle](https://github.com/bonnamainmichelle)

**LinkedIn:** [Michelle Bonnamain](https://www.linkedin.com/in/michelle-bonnamain/)

---

<div align="center">

**"Quality is not just about finding defects,**  
**but about building confidence through evidence."**

</div>
