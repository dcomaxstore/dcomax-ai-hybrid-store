# Dcomax AI Hybrid Store — Deployable ZIP (Hybrid mode)

This package is prepared for **GitHub** and **Netlify** deployment. It includes a hybrid static + serverless setup. Follow the steps below to publish the site and enable auto-refresh of trending products.

## Quick deploy (recommended)
1. Create the GitHub repository `dcomax-ai-hybrid-store` under your account `dcomaxstore`.
2. Extract this ZIP locally.
3. Run the following commands from inside the project folder:
```bash
git init
git branch -M main
git remote add origin https://github.com/dcomaxstore/dcomax-ai-hybrid-store.git
git add .
git commit -m "Initial commit - Dcomax AI Hybrid Store"
git push -u origin main
```
4. Go to https://app.netlify.com/start and connect the GitHub repo to Netlify (login with dcomaxstore@gmail.com).
5. In Netlify site settings → Environment variables: add PAYSTACK_SECRET (your Paystack secret key).
6. Optional: add TREND_API_KEY if you have a trending products provider (Minea/Ecomhunt/CJ).

## Local testing
- Test the product structure: `node scripts/test_products.js`
- Manually run an auto-refresh test: `node scripts/auto_refresh.js`

## Notes
- `functions` folder contains serverless Netlify functions:
  - `get_products.js` serves `/products.json` when static fetch fails.
  - `paystack_charge.js` initializes Paystack transactions (set PAYSTACK_SECRET env var).
  - `order_webhook.js` placeholder for incoming webhooks.
- The GitHub Actions workflow will run daily and update `products.json` by invoking `scripts/auto_refresh.js`.
- Images are placeholders — replace `/assets/images/*.jpg` with real product images for better conversion.

## Support
If you deploy and see `Failed to load products`, open the browser console and check the network tab for the product fetch URL. The client will try `/products.json` and then `/.netlify/functions/get_products`.

