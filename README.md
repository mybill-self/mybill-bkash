# bKash for MyBill

bKash Tokenized Checkout. Customers pay from their bKash wallet; refunds go through the bKash API.

This is the official bKash payment gateway for [MyBill](https://mybill.com.bd), the self-hosted billing and hosting-automation platform. Install it from **Admin → App Store** inside MyBill; you do not need to download anything by hand.

- bKash website: https://www.bkash.com/en/business/pgw
- bKash API documentation: https://developer.bka.sh/v1.2.0-beta/docs/tokenized-checkout-overview

## What it does

- Refunds through the API

## Supported currencies

BDT

## Installing

1. In MyBill, open **Admin → App Store**.
2. Find **bKash** and press **Install**.
3. Enter your admin password to confirm.
4. Configure it under the matching Setup page and enter the bKash credentials below.

## Configuration

### Settings this integration needs

| Setting | Type | Required |
| --- | --- | --- |
| App Key | text | Yes |
| App Secret | password | Yes |
| Username | text | Yes |
| Password | password | Yes |

## Requirements

- MyBill 1.0.50 or newer
- A licensed MyBill installation

## Version

Current release: **1.0.0**. See [CHANGELOG.md](CHANGELOG.md) and the [Releases](https://github.com/mybill-self/mybill-bkash/releases) page.

## Support

This package is maintained by the MyBill team. For help, see https://mybill.com.bd or contact MyBill support.

## Licence

Proprietary. The published package is distributed in encoded form and requires a valid MyBill licence to run. All rights reserved.
