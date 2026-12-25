# toyyibPay integration reference

Package version 1.0.0. Part of [MyBill](https://mybill.com.bd).

## Module contract

- Kind: payment gateway
- Slug: `toyyibpay`
- Class: `Modules\PaymentGateways\Toyyibpay\ToyyibpayGateway`
- Installed path: `modules/payment-gateways/toyyibpay/ToyyibpayGateway.php`

## Features

- `webhooks` — signed webhook notifications

## Settings

- `secret_key` (password), required — User Secret Key. From your toyyibPay dashboard. In test mode use the key from your dev.toyyibpay.com sandbox account.
- `category_code` (text), required — Category Code. Create a category in toyyibPay and paste its code here. Bills are created under it.
- `channel` (select) — Payment methods. Which payment methods the customer can choose on the toyyibPay page.
- `charge_customer` (select) — Who pays the FPX fee. If the customer pays, the FPX fee is added on the toyyibPay page.
- `duitnow_qr` (select) — DuitNow QR. Only if DuitNow QR is activated on your toyyibPay account.

## Installing

Install this integration from **Admin → App Store** in MyBill. The App Store verifies the package signature and checksum, extracts it, runs a smoke test and rolls back automatically if anything fails.
