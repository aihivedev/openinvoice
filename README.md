# OpenInvoice

OpenInvoice is an open-source invoicing and quotation application for freelancers and small businesses.

**Status:** Early development · Version 0.1.0  
**Licence:** MIT

## Features in the first working version

- Create and edit invoices and quotations
- Add multiple line items
- Calculate line totals, subtotal, VAT and grand total
- Choose 0%, 5% or 20% VAT per line
- Record document statuses
- Save business and customer details
- Search documents
- Print documents or save them as PDF using the browser print dialogue
- Store data locally in the browser

## Run locally

Requirements: Node.js 20 or newer and npm.

```bash
npm install
npm run dev
```

Open the local URL shown by Vite.

To create a production build:

```bash
npm run build
npm run preview
```

## Data and privacy

This initial version stores documents and business settings in the browser's local storage. Data is not synchronised between devices and may be lost if browser data is cleared. Export/backup and multi-user storage are planned for later releases. Do not use this prototype as the sole record-keeping system for statutory accounting.

## WordPress integration

A companion WordPress plugin is planned. The intended integration is a shortcode/block interface backed by a separately hosted OpenInvoice application or a WordPress REST API. It is not included as a production-ready integration in this release.

## Contributing

Issues and pull requests are welcome. Please include steps to reproduce bugs and tests for changes to financial calculations.

## Roadmap

- [ ] Automated calculation tests
- [ ] Data export and backup
- [ ] PDF layout and branding options
- [ ] Multi-currency and configurable tax profiles
- [ ] WordPress integration
- [ ] Accessibility and localisation improvements

## Disclaimer

OpenInvoice is software, not accounting or tax advice. Users are responsible for checking invoices, tax treatment and applicable legal requirements.
