# Stripe launch checklist

The public GitHub Pages gallery remains a portfolio with a local selection bag; checkout is intentionally disabled. Before enabling commercial checkout, deploy this repository on a hosting service suitable for commerce (e.g. Cloudflare Pages), then configure Stripe.

1. Activate a Stripe account and payouts. Never commit secret keys.
2. Create a one-time $350 USD product for Mourning Light. Confirm physical dimensions, shipping, taxes, returns and contact details. Limit purchases to one original; use an inventory-aware backend for a multi-item cart and atomic holds, or a single Stripe Payment Link limited to one completed payment for the current single artwork. Verify concurrency behavior before launch.
3. Configure Stripe-hosted checkout, receipt emails and fulfillment. Use test mode before switching live.
4. Connect the payment link or checkout endpoint on the commerce host, confirm final order state using Stripe-verified payment status, and update artwork to acquired only after payment. Update privacy, FAQ, terms and shipping/returns policies before activation.

Do not mark selection as reserved. Do not show Acquisition Confirmed until payment is verified.
