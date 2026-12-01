# Clientexec bKash Tokenized Payment Gateway (URL based)

bKash tokenized checkout for Clientexec **7.x** (PHP **8.2+**).

## Install / upgrade

1. Upload the zip to the Clientexec root and extract it (it creates/overwrites `plugins/gateways/bkash/`).
   Upgrading from v1.x: extract over the old files. Do not skip this, the old `bKash.php` is replaced on purpose.
2. Clientexec > Settings > Plugins > Payment Processors > **bKash**. Existing settings are kept (same setting names).
3. Test with **Test Mode** on first (sandbox credentials), then switch to live.

## Notes

* Invoice currencies: BDT and USD. USD needs the **USDBDT Price** setting. Other currencies are refused instead of being sent to bKash as BDT.
* **Transaction Prefix** (optional) is added in front of the invoice number sent to bKash.
* On Clientexec 7.2+ the settings page shows the callback URL.

## Changes in v2.0

* Calls bKash **Execute Payment** after the customer returns (v1 never did), and confirms through the status API if execute is inconclusive.
* Callback no longer trusts the browser: amount, invoice, currency and USD rate are bound to an HMAC inside `payerReference` and verified against bKash's own response.
* Removed the `bKash.php` code that ran on every include and accepted `pay_url`/credentials from `$_POST`.
* Grant token cached (about 1 hour) instead of one token per request.
* Single cURL transport (no `allow_url_fopen`), TLS verification explicit, redirect only to bkash.com / bka.sh hosts.
* No more float rounding errors on amounts, no more silent 0 amount when the USD rate is empty.
* Payment recording is serialized per payment ID (no double posting on refresh), bKash TrxID stored as transaction ID.
* PHP 8.2+ clean (no dynamic properties), `curl_close()` free, secret fields use password inputs, `callback.php` no longer depends on the working directory.
* `bKashQuery.php` is now an empty stub (kept only so upgrades overwrite the old file). You can delete it.
