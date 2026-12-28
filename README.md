# egulias/email-validator 1.2.15 with security fixes, running clean on PHP 7.4, for EC-CUBE 3.0.x

[![tests](https://github.com/umiushi-lab/email-validator/actions/workflows/tests.yml/badge.svg?branch=eccube3%2F1.2)](https://github.com/umiushi-lab/email-validator/actions/workflows/tests.yml) [![OpenSSF Scorecard](https://api.scorecard.dev/projects/github.com/umiushi-lab/email-validator/badge)](https://scorecard.dev/viewer/?uri=github.com/umiushi-lab/email-validator)

EC-CUBE 3.0.18 requires `egulias/email-validator` `^1.2`. 1.2.15 raises a notice on PHP 7.4. This fork keeps 1.2.15, fixes it, and backports the published security fixes.

## Fixed

| Where | What |
|---|---|
| `Parser/Parser.php` | "Trying to access array offset on value of type null" when there is no previous token |
| GHSA-9h5m-6mj8-8r36 | Any bytes after a domain literal were accepted, including CRLF that could reach SMTP commands |
| GHSA-gqww-hx7q-rvqm | An unfolded CRLF was accepted in a quoted local part, a comment and a domain literal (the published range starts at 1.2.17, but 1.2.15 accepts it too) |

Not ported: GHSA-8fc8-4g95-gg3h (quadratic CPU use on long Unicode domain labels). 1.2.15 does not have the code: it never calls `idn_to_ascii()` and does not accumulate labels, and the time stays proportional to the length (40,000 characters in 0.05 s).

## Install

Requires Composer 2. In the shop's project root:

```
composer require umiushi-lab/email-validator:^1.2.15
```

The package `replace`s `egulias/email-validator` 1.2.15, so Composer removes the original and every other package keeps working against the same version.

## What this is, and is not

- The base is exactly the version EC-CUBE 3.0.18 ships. Nothing is upgraded; each fix is its own commit on the `eccube3/1.2` branch.
- Checked by running an EC-CUBE 3.0.18 shop (front pages, guest checkout to completion, contact form, admin screens) on PHP 7.1 and PHP 7.4 and comparing what PHP reports: with these changes PHP 7.4 reports nothing that PHP 7.1 does not.
- This is not an official release of the upstream project and is not supported by its maintainers. Upstream: https://github.com/egulias/EmailValidator
- EC-CUBE 3 が使っているバージョンのまま、PHP 7.4 で出る注意と警告と、公表された弱点だけを直したものです。保守: うみうしラボ
