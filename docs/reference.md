# bKash integration reference

Package version 1.0.0. Part of [MyBill](https://mybill.com.bd).

## Module contract

- Kind: payment gateway
- Slug: `bkash`
- Class: `Modules\PaymentGateways\Bkash\BkashGateway`
- Installed path: `modules/payment-gateways/bkash/BkashGateway.php`

## Features

- `refunds` — refunds through the API

## Settings

- `app_key` (text), required — App Key
- `app_secret` (password), required — App Secret
- `username` (text), required — Username
- `password` (password), required — Password

## Installing

Install this integration from **Admin → App Store** in MyBill. The App Store verifies the package signature and checksum, extracts it, runs a smoke test and rolls back automatically if anything fails.
