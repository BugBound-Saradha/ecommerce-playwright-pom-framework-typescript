# 🛒 E-Commerce Playwright POM Framework (TypeScript)

A scalable and maintainable **end-to-end test automation framework** for eCommerce applications built using **Playwright**, **TypeScript**, and the **Page Object Model (POM)** design pattern.

---

## 🚀 Features

- ✅ Playwright for fast and reliable browser automation
- ✅ TypeScript for type safety and better maintainability
- ✅ Page Object Model (POM) for clean test structure
- ✅ Modular and scalable architecture
- ✅ Cross-browser testing (Chromium, Firefox, WebKit)
- ✅ API + UI test support
- ✅ Reusable utilities and fixtures
- ✅ Environment-based configuration
- ✅ CI/CD ready (GitHub Actions compatible)

---

## 📂 Project Structure

```

ecommerce-playwright-pom-framework-typescript/
│
├── pages/                # Page Object classes
├── tests/                # Test specifications
├── test-data/            # Test data (JSON files)
├── fixtures/             # Custom fixtures & setup
├── utils/                # Helper utilities
├── config/               # Environment configs
├── playwright.config.ts  # Playwright configuration
├── package.json
└── README.md

````

---

## 🧠 Framework Design

This framework follows the **Page Object Model (POM)** pattern:

- Each page is represented as a class
- Locators and actions are encapsulated
- Tests remain clean and readable
- Improves reusability and maintainability :contentReference[oaicite:1]{index=1}

---

## ⚙️ Prerequisites

Make sure you have:

- Node.js (v18+ recommended)
- npm or yarn
- Playwright installed

---

## 📦 Installation

```bash
# Clone the repository
git clone https://github.com/BugBound-Saradha/ecommerce-playwright-pom-framework-typescript.git

# Navigate into the project
cd ecommerce-playwright-pom-framework-typescript

# Install dependencies
npm install

# Install Playwright browsers
npx playwright install
````

---

## ▶️ Running Tests

### Run all tests

```bash
npm run test
```

### Run specific test file

```bash
npx playwright test tests/example.spec.ts
```

### Run in headed mode

```bash
npx playwright test --headed
```

### Run in specific browser

```bash
npx playwright test --project=chromium
```

---

## 🌍 Environment Configuration

Create a `.env` file:

```env
BASE_URL=https://example-ecommerce.com
USERNAME=testuser
PASSWORD=secret
```

Access variables using:

```ts
process.env.BASE_URL
```

---

## 🧪 Example Test

```ts
import { test, expect } from '@playwright/test';
import { HomePage } from '../pages/HomePage';

test('User can search for a product', async ({ page }) => {
  const home = new HomePage(page);

  await home.navigate();
  await home.searchProduct('Laptop');

  await expect(page).toHaveURL(/search/);
});
```

---

## 📊 Reporting

* HTML reports (default Playwright)
* Extendable with Allure / custom reporters

```bash
npx playwright show-report
```

---

## 🔁 CI/CD Integration

This framework supports CI pipelines:

* GitHub Actions
* Jenkins
* Azure DevOps

Example workflow steps:

* Install dependencies
* Install browsers
* Run tests
* Publish reports

---

## 🤝 Contributing

Contributions are welcome!

1. Fork the repo
2. Create a feature branch
3. Commit changes
4. Open a Pull Request

---

## 📌 Best Practices

* Keep tests independent
* Use reusable page objects
* Avoid hardcoded waits
* Use fixtures for setup/teardown
* Store test data separately

---

## 📄 License

This project is licensed under the MIT License.

---

## 👩‍💻 Author

Developed by **BugBound-Saradha**

---

## ⭐ Support

If you find this useful, give it a ⭐ on GitHub!
