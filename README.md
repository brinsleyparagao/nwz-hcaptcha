# NIBWOZ hCaptcha

hCaptcha protection for the native WordPress forms and the classic WooCommerce forms, verified on the server before WordPress processes the submission.

[![License: GPL v2 or later](https://img.shields.io/badge/License-GPLv2%2B-blue.svg)](LICENSE)
![WordPress 7.0+](https://img.shields.io/badge/WordPress-7.0%2B-21759b)
![PHP 8.3+](https://img.shields.io/badge/PHP-8.3%2B-777bb4)

## Protected forms

- **WordPress:** login, registration, lost password, reset password and comments.
- **WooCommerce (classic templates):** login, registration, lost password, reset password and checkout.

## Features

- Choose which forms require the challenge.
- Visible or invisible widget, light or dark theme, normal or compact size, scale, alignment and spacing, with per-form overrides.
- Whitelist of IPs and CIDR ranges, a quick button to add the current IP, and an option to exempt logged-in administrators.
- Cloudflare detection, optional trust of the visitor IP reported by Cloudflare, and support for trusted reverse proxies.
- Fail-closed option: block submissions when hCaptcha does not respond.
- Optional diagnostic log without IPs, tokens or keys.
- English and Brazilian Portuguese included.

## Requirements

- WordPress 7.0 or later
- PHP 8.3 or later
- An [hCaptcha](https://www.hcaptcha.com/) account (Site key and Secret key)

## Installation

1. Download `nibwoz-hcaptcha.zip` from the [latest release](../../releases/latest).
2. In WordPress, go to **Plugins → Add New → Upload Plugin**, choose the zip and activate it.
3. Go to **Tools → NWZ hCaptcha → Access keys** and enter the Site key and Secret key.
4. Under **Protected forms**, choose where the challenge is required.

Until both keys are set, protected forms reject submissions. Add your own IP to the whitelist first if you need to sign in while configuring.

## External services and privacy

The plugin talks only to hCaptcha (Intuition Machines, Inc.):

- the visitor's browser loads `https://js.hcaptcha.com/1/api.js` on pages with a protected form;
- on submission, your server sends the response token, the keys and, when known, the visitor IP to `https://api.hcaptcha.com/siteverify`.

Nothing is sent before a protected form is shown or submitted, and nothing is sent to NIBWOZ. Settings stay in the WordPress options table; no cookies, no statistics.
See the [hCaptcha terms](https://www.hcaptcha.com/terms) and [privacy policy](https://www.hcaptcha.com/privacy).

## Changelog

See the `Changelog` section of [readme.txt](readme.txt).

## Security

See [SECURITY.md](SECURITY.md).

## Support

- Knowledge base: https://central.nibwoz.com/knowledgebase
- Ticket: https://central.nibwoz.com/submitticket.php?step=2&deptid=1
- Email: falecom@nibwoz.com

## License

[GNU GPL v2 or later](LICENSE) © 2026 Brinsley Aragão / NIBWOZ. The bundled fonts (Manrope and Changa) use the SIL Open Font License 1.1.

---

**Português:** plugin de proteção hCaptcha para os formulários nativos do WordPress e do WooCommerce clássico, com interface em português do Brasil incluída. Instalação e configuração em **Ferramentas → NWZ hCaptcha**.
