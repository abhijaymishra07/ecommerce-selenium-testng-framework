# E-commerce checkout regression framework

[![Java](https://img.shields.io/badge/Java-17-ED8B00?logo=openjdk&logoColor=white)](#tools--technologies-used)
[![Selenium](https://img.shields.io/badge/Selenium-4-43B02A?logo=selenium&logoColor=white)](#tools--technologies-used)
[![TestNG](https://img.shields.io/badge/TestNG-7-FF6A00)](#tools--technologies-used)
[![Maven](https://img.shields.io/badge/Maven-3.9-C71A36?logo=apachemaven&logoColor=white)](#tools--technologies-used)

Java, Selenium WebDriver, TestNG, and Maven regression for catalogue, basket, payment, and confirmation on a UK digital-commerce release train.

**Portfolio:** [abhijaymishra07.github.io/uk-recruiter-portfolio](https://abhijaymishra07.github.io/uk-recruiter-portfolio) · **Profile:** [github.com/abhijaymishra07](https://github.com/abhijaymishra07)

---

## Business Problem

Checkout failures were reaching United Kingdom customers first. The weekly release train had no reliable, repeatable regression for cart, payment, and order confirmation. Defects arrived as tickets from operations rather than as failed tests in CI. Release managers could not see pass rate, flake rate, or failing cases without opening the suite by hand.

---

## Objectives

1. Catch payment and cart breaks on every build, before a release candidate is signed off.
2. Give a release manager a report that can be read in two minutes (pass rate, flake rate, severity).
3. Keep overnight regression inside a two-hour window without dropping coverage of the checkout path.
4. Hold flake rate under 3% after the first two sprints so failures remain actionable.

---

## Tools & Technologies Used

| Layer | Choice |
| --- | --- |
| Language | Java 17 |
| Browser automation | Selenium WebDriver 4 |
| Test runner | TestNG 7 |
| Build | Maven 3.9 |
| Design | Page Object Model (POM) |
| CI | GitHub Actions (Chrome, parallel suites) |
| Reporting | TestNG HTML + Allure |
| Assertions | AssertJ |

---

## Methodology

Smoke on every commit. Full overnight suite with parallel browsers. Failures tagged by severity and linked to tickets.

### Folder structure

```text
ecommerce-selenium-testng-framework/
├── pom.xml
├── src/
│   ├── main/java/com/northbridge/checkout/
│   │   ├── pages/          # CataloguePage, BasketPage, PaymentPage, ConfirmationPage
│   │   ├── config/         # WebDriver factory, environment, timeouts
│   │   └── reporting/      # Allure steps, screenshot on failure
│   └── test/java/com/northbridge/checkout/
│       ├── smoke/          # Commit-level path: add to basket → pay
│       ├── regression/     # Overnight: cards, wallets, guest vs account, edge cases
│       └── data/           # TestNG DataProviders
├── testdata/
│   └── checkout.csv
└── reports/                # Generated HTML / Allure (not committed)
```

### Setup commands

```bash
git clone https://github.com/abhijaymishra07/ecommerce-selenium-testng-framework.git
cd ecommerce-selenium-testng-framework
mvn -q -DskipTests dependency:go-offline

# Smoke (each commit)
mvn test -Psmoke

# Full overnight regression (parallel)
mvn test -Pregression -DthreadCount=4

# Allure after a run
mvn allure:serve
```

ChromeDriver is resolved at runtime via Selenium Manager. Set `BASE_URL` and credentials in `.env.example` (never commit secrets).

---

## Results & Outcomes

| Metric | Before | After |
| --- | --- | --- |
| Overnight regression duration | 6.2 hours | **2.0 hours** (68% faster) |
| Flake rate (sprints 3+) | Unmeasured / noisy | **Under 3%** |
| Checkout defects first seen by | Customers / operations | **CI TestNG report** |
| Cases in the full suite | Fragmented scripts | **412** organised cases |

### Screenshot placeholders

Replace these files with captures from a real run before pinning the repository.

| Asset | Path | What it should show |
| --- | --- | --- |
| TestNG dashboard | `docs/screenshots/testng-dashboard.png` | Pass / skip / fail counts and 97% pass rate |
| Failing payment case | `docs/screenshots/payment-failure.png` | Allure step with screenshot on assertion |
| CI summary | `docs/screenshots/github-actions.png` | Smoke job on pull request, regression on `main` |

![TestNG execution dashboard](docs/screenshots/testng-dashboard.png)

![Payment assertion failure in Allure](docs/screenshots/payment-failure.png)

---

## Licence

Sample case study for a UK-facing portfolio. Swap in the client’s repositories, URLs, and figures before publication.
