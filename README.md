# toyyibPay for MyBill

FPX online banking, cards, e-wallets and DuitNow QR in Malaysia through toyyibPay, confirmed with the toyyibPay API.

This is the official toyyibPay payment gateway for [MyBill](https://mybill.com.bd), the self-hosted billing and hosting-automation platform. Install it from **Admin → App Store** inside MyBill; you do not need to download anything by hand.

- toyyibPay website: https://toyyibpay.com
- toyyibPay API documentation: https://toyyibpay.com/apireference/

## What it does

- Signed webhook notifications

## Supported currencies

MYR

## Installing

1. In MyBill, open **Admin → App Store**.
2. Find **toyyibPay** and press **Install**.
3. Enter your admin password to confirm.
4. Configure it under the matching Setup page and enter the toyyibPay credentials below.

## Configuration

### Settings this integration needs

| Setting | Type | Required |
| --- | --- | --- |
| User Secret Key | password | Yes |
| Category Code | text | Yes |
| Payment methods | select | No |
| Who pays the FPX fee | select | No |
| DuitNow QR | select | No |

- **User Secret Key** — From your toyyibPay dashboard. In test mode use the key from your dev.toyyibpay.com sandbox account.
- **Category Code** — Create a category in toyyibPay and paste its code here. Bills are created under it.
- **Payment methods** — Which payment methods the customer can choose on the toyyibPay page.
- **Who pays the FPX fee** — If the customer pays, the FPX fee is added on the toyyibPay page.
- **DuitNow QR** — Only if DuitNow QR is activated on your toyyibPay account.

## Requirements

- MyBill 1.0.61 or newer
- A licensed MyBill installation

## Version

Current release: **1.0.0**. See [CHANGELOG.md](CHANGELOG.md) and the [Releases](https://github.com/mybill-self/mybill-toyyibpay/releases) page.

## Support

This package is maintained by the MyBill team. For help, see https://mybill.com.bd or contact MyBill support.

## Licence

Proprietary. The published package is distributed in encoded form and requires a valid MyBill licence to run. All rights reserved.
