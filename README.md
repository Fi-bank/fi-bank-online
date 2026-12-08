# Fi-Bank Online — UI Preview

A responsive React/Vite frontend preview inspired by the supplied banking dashboard reference.

## Important scope
This repository is a **visual prototype only**. It is not a bank, does not open accounts, does not connect to payment rails, and does not create or verify IBANs. All displayed balances, names and transactions are fictional test data. Do not enter real customer or payment information.

A production financial service requires a properly authorised banking/EMI partner, jurisdiction-specific legal review, approved APIs, KYC/AML controls, security testing, audit logs, and operational procedures. Real balances and account details must come from the regulated provider's API, not editable browser fields.

## Run locally
1. Install Node.js (LTS).
2. In this folder run `npm install`.
3. Run `npm run dev`.
4. Open the local URL printed by Vite.

## Publish a preview with GitHub
1. Create a GitHub repository named `fi-bank-online`.
2. Upload the project files (or push this folder using Git).
3. For a public preview, use a hosting provider such as Vercel or Netlify and import the repository.
4. Configure the build command as `npm run build` and output directory as `dist`.

GitHub Pages can also host a static preview with a Vite base-path configuration. A deployment provider is usually simpler for the first preview.

## Next production discovery items
- Country/jurisdiction where the service will operate.
- Name of the licensed bank or electronic-money institution partner.
- Partner's approved sandbox/API documentation.
- Whether the product is an account-information view, payment initiation service, or both.
