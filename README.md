# CashApp2Crypto for WooCommerce

[Payment Legend](https://paymentlegend.com/cashapp2crypto) helps WooCommerce stores accept one-time payments from eligible Cash App users. Buyers approve a transfer in Cash App. Merchants receive native USDC in their Polygon wallet.

**[Get the WooCommerce plugin](https://paymentlegend.com/cashapp2crypto) · [Watch a 28-second checkout demo](https://paymentlegend.com/guides/accept-cash-app-payments-online#demo) · [Browse the merchant guides](https://paymentlegend.com/guides)**

## What happens at checkout?

A buyer chooses CashApp2Crypto, opens the payment instructions and reviews the amount and network in Cash App. After Payment Legend verifies payment, WooCommerce updates the order automatically.

The demo simulates a $5 order. Its QR code opens the setup guide. It cannot transfer funds.

| Example order | Amount |
| --- | ---: |
| Checkout total | $5.00 |
| Payment Legend service fee (3.75%) | 0.1875 USDC |
| Merchant receives | 4.8125 USDC |

The plugin is free to install. Buyers may pay network fees. [Calculate the payout for your order size](https://paymentlegend.com/guides).

## Set up your store

1. Confirm that your WooCommerce store uses HTTPS and USD pricing. Review the [current requirements](https://paymentlegend.com/cashapp2crypto).
2. [Download the plugin ZIP](https://paymentlegend.com/easy-pay/paymentlegend-easy-pay.zip). In WordPress, choose **Plugins → Add New Plugin → Upload Plugin**, then install and activate it.
3. Open **WooCommerce → Settings → Payments → CashApp2Crypto**. Enter your public payout address for native USDC on Polygon. Check the full address before saving. Saving starts live registration and creates a permanent payout split.
4. Once registration succeeds, place a small order and confirm the paid status in WooCommerce and the deposit in your wallet. A live payment transfers real funds.

Never enter a seed phrase or private key. Verify that your wallet supports the correct asset and network before accepting payments.

## Frequently asked questions

**Do I need a Payment Legend account?**  
Payment Legend requires no account signup, KYC or KYB for this integration. Buyer eligibility and wallet provider requirements may vary.

**Can I use this for automatic renewals?**  
Each payment requires buyer approval. A customer can pay a new invoice manually at renewal.

**Can I receive dollars in my bank account?**  
CashApp2Crypto delivers USDC to a Polygon wallet. Converting USDC to dollars and withdrawing to a bank are separate steps.

**What if an order still shows as pending?**  
Check the WooCommerce order status and payment instructions before asking the buyer to try again. Wait for confirmed payment before fulfilling the order. A screenshot alone cannot verify payment.

**Can I integrate a custom store?**  
See the [developer documentation](https://paymentlegend.com/cashapp2crypto/developers) for the hosted checkout integration.

## About this repository

This repository contains merchant documentation only. Use the plugin download above for WordPress installation. Keep customer details, wallet credentials and private order information out of public GitHub issues.

CashApp2Crypto is an independent Payment Legend integration. It is separate from Cash App Pay and has no endorsement from Cash App or Block. [Service terms and privacy](https://paymentlegend.com/cashapp2crypto/service)
