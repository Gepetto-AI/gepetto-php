# Changelog

## 0.3.0

- `deleteJob()`: deletes the images of a finished job and what was sent with it.

## 0.2.0

- Videos: `cameraMove()` (0.80 €) and `transition()` (1.60 €), `listTransitions()`. Live keys only; they wait up to 30 minutes, or return at once with `webhook`.

## 0.1.2

- Support email: contact@gepettoapp.com.

## 0.1.1

- `composer require gepetto/sdk`: the SDK is on Packagist.
- CHANGELOG.md.

## 0.1.0

- Every tool of the Gepetto API v2: enhance, declutter, furnish, sunshine, creativeRedesign, surfaces, upscale.
- Waits for the image; retries with the same idempotency key; follows the job if the connection drops.
- `GepettoException` with `errorCode`, `param`, `status`, `jobId`.
- Lists, jobs, account, usage. `Webhook::verify()`. `Gepetto::maskFromFile()`.
