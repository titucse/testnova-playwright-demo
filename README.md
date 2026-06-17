# testnova-playwright-demo

Sample Playwright suite for smoke-testing the **TestNova runner** (GitHub-connect, upload-zip, live/log view, PDF report, scheduled run).

Target site: [SauceDemo / Swag Labs](https://www.saucedemo.com) — public, stable, no setup. Credentials are baked into the tests (`standard_user` / `secret_sauce`).

## 10 tests

**`tests/login.spec.ts` — Login (4: 1 positive, 3 negative)**
1. ✅ valid credentials reach inventory
2. ❌ locked-out user rejected
3. ❌ wrong password rejected
4. ❌ empty username → required-field error

**`tests/shop.spec.ts` — Shop feature (6)**
5. inventory lists all six products
6. add one item → cart badge = 1
7. add two items → cart badge = 2
8. remove item → cart badge clears
9. sort price low-to-high → ascending order
10. complete checkout → "Thank you for your order!"

## Run locally

```bash
npm install
npx playwright install chromium
npm test
npm run test:report   # open the HTML report
```
