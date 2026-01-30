# legendary-waffle
This repository serves as a centralized hub for my automated testing projects, coding challenges, and QA concept demonstrations. Here, I experiment with various frameworks, tools, and best practices across Java, Python, and JavaScript.

Language	UI Frameworks	API Testing	Build Tools/Runners
Java	Selenium WebDriver	RestAssured	Maven, TestNG, JUnit
Python	Selenium, Playwright	Requests	Pytest, Pip
JavaScript	Cypress, Playwright	SuperTest	npm, Mocha/Chai

The repository is organized by language and testing type for easy navigation:

root/
├── ☕ java-practice/
│   ├── selenium-pom-demo/    # Page Object Model implementation
│   └── api-restassured/      # Backend API test suite
│
├── 🐍 python-scripts/
│   ├── pytest-suite/         # Automated test suite using Pytest
│   └── utility-scripts/      # Data generation & helper scripts
│
├── 🌐 js-cypress/
│   ├── e2e-tests/            # End-to-End tests with Cypress
│   └── component-tests/      # Component testing examples
│
└── 📄 README.md

Key Concepts Demonstrated

Design Patterns: Implementation of Page Object Model (POM), Factory Pattern, and Singleton.

API Testing: JSON Schema validation, status code verification, and data integrity checks.

Data-Driven Testing (DDT): executing tests using external data sources (CSV, JSON, Excel).

Reporting: Integration with Allure Report or native HTML reports.

CI/CD Basics: Basic configurations for running tests in pipelines (e.g., GitHub Actions).

