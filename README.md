# Mage2Expert Guest Orders – Hyvä Compatibility

Makes [Mage2Expert Guest Orders](https://magentoexpert.co.in/extensions/guest-orders.html) work on stores that use the [Hyvä Theme](https://www.hyva.io/).

The base module stays responsible for all features: the email + one-time code lookup, rate limits, honeypot,
CAPTCHA checks, the guest order list and order pages, reorder, adding guest orders to a customer account,
emails, the admin and the APIs. This module only replaces the base module's Luma (RequireJS / KnockoutJS / LESS)
storefront output with Hyvä templates:

- "Find My Orders" page: email step and verification-code step as Tailwind cards with native form validation
  and a plain JavaScript "Resend Code" countdown,
- CAPTCHA on the lookup form: Magento's image CAPTCHA (with a reload button) or Google reCAPTCHA rendered
  through Hyvä's reCAPTCHA view model, depending on the base module's setting,
- the guest "My Orders" list as a responsive table, including the "Add to My Account" banner and buttons,
- the "Log In / Continue as Guest" reorder choice as a native dialog (no RequireJS modal),
- the guest order page: header with date, status, Reorder and Add to My Account buttons, tab bar, and Hyvä
  styled Items Ordered, Invoices, Order Shipments (with tracking popup) and Refunds tabs, totals and the
  Order Information card,
- the "Find My Orders" link in the Hyvä header customer menu (Hyvä has no top links block),
- removes the base module's RequireJS components and Luma CSS from Hyvä pages, so no RequireJS errors appear
  in the browser console.

## Requirements

- Magento Open Source / Adobe Commerce 2.4.4 or later, PHP 8.1 – 8.5
- [Mage2Expert Guest Orders](https://magentoexpert.co.in/extensions/guest-orders.html) (`mage2expert/module-guest-orders`) 1.x
- Hyvä Theme 1.3 or later with `hyva-themes/magento2-compat-module-fallback`

## Installation

```bash
composer require mage2expert/hyva-compat-guest-orders
bin/magento setup:upgrade
bin/magento hyva:config:generate
cd app/design/frontend/<Vendor>/<theme>/web/tailwind && npm run build
bin/magento cache:flush
```

## Notes

- Header link: Hyvä shows the link in the customer menu when "Show in Top Links" is enabled in the base
  module. Hyvä's footer links are part of the theme's footer template, so the "Show in Footer Links" setting
  has no effect on Hyvä; add the link to your footer (for example in a CMS block) if you want it there.
- Google reCAPTCHA uses the keys from Stores > Configuration > Security > Google reCAPTCHA Storefront,
  exactly like the base module.

## Support

Magento Expert – <https://magentoexpert.co.in> – sukumargorai@gmail.com
