# NIBWOZ hCaptcha

hCaptcha for WordPress and classic WooCommerce forms: login, registration, password reset, comments and checkout, with IP whitelist and Cloudflare.

![Latest release](https://img.shields.io/github/v/release/brinsleyparagao/nwz-hcaptcha?label=release) ![WordPress 7.0+](https://img.shields.io/badge/WordPress-7.0%2B-21759b) ![Tested up to 7.2](https://img.shields.io/badge/tested%20up%20to-7.2-21759b) ![PHP 8.3+](https://img.shields.io/badge/PHP-8.3%2B-777bb4) ![License: GPL-2.0-or-later](https://img.shields.io/badge/license-GPL--2.0--or--later-blue)

## The problem

Login, registration, password reset and comment forms are the first targets of bots: password guessing, fake accounts and comment spam. On WooCommerce stores the same happens on the account forms and at checkout. A challenge shown in the browser does nothing if the server never checks it, and a site behind Cloudflare or a proxy sees the proxy address instead of the visitor's.

## How it works

1. **Keys**: you enter the Site key and Secret key of a site created in the hCaptcha dashboard.
2. **Forms**: you choose which WordPress and WooCommerce forms require the challenge.
3. **Challenge**: on those forms the hCaptcha widget is added, visible or invisible, with the theme, size, scale and alignment you set, globally or per form.
4. **Verification**: when the form is submitted, the server sends the response token to hCaptcha and lets WordPress continue only if hCaptcha confirms it.
5. **Exemptions**: whitelisted IPs and CIDR ranges, and optionally logged-in administrators, skip the challenge; nothing from hCaptcha is loaded for them.

The screens are under **Tools > NWZ hCaptcha**.

## Security and privacy

- Every protected submission is verified on the server before WordPress processes it. A missing, oversized or reused token is rejected.
- Fail-closed by default: when hCaptcha does not answer or returns invalid data, protected forms are blocked. This can be turned off.
- Behind Cloudflare, the IP reported by Cloudflare is used only when you enable it; trusted reverse proxies are configurable. The plugin never changes these options on its own.
- If another hCaptcha integration is active, the plugin suspends its protection and shows a notice, to avoid two verifications on the same form.
- Data: settings, the hCaptcha keys and the whitelist in the WordPress options table. The Secret key is not shown in the panel unless an administrator asks to reveal it. The optional diagnostic log is written to the server temporary folder with only the date, the form context and the result, without IPs, tokens or keys.
- External requests: to hCaptcha only. On pages with a protected form, the visitor's browser loads `https://js.hcaptcha.com/1/api.js`; on submission, the server sends the response token, the keys and, when known, the visitor IP to `https://api.hcaptcha.com/siteverify`. No telemetry, nothing is sent to NIBWOZ. See the hCaptcha [terms](https://www.hcaptcha.com/terms) and [privacy policy](https://www.hcaptcha.com/privacy).
- Deactivating keeps everything. Uninstalling deletes the plugin data only when **Delete all data on uninstall** is on (**Tools > NWZ hCaptcha > About**).
- Source strings in English, with a bundled Brazilian Portuguese (pt_BR) translation and the POT file in `languages/`.
- To report a vulnerability, see [SECURITY.md](SECURITY.md).

## Requirements

| Requirement | Version |
|---|---|
| WordPress | 7.0 or later (tested up to 7.2) |
| PHP | 8.3 or later |
| Site type | Single site |
| Latest release | 1.3.12 |

## Installation

1. Download `nibwoz-hcaptcha.zip` from the [latest release](../../releases/latest).
2. In WordPress, go to **Plugins > Add New Plugin > Upload Plugin**, choose the ZIP file and click **Install Now**, then **Activate**.
3. Open **Tools > NWZ hCaptcha > Access keys** and enter the Site key and Secret key of your hCaptcha site. Until both keys are set, protected forms reject submissions; add your own IP to the whitelist first if you need to sign in while configuring.

Main features:
- **Protected forms**: WordPress login, registration, lost password, reset password and comments; WooCommerce (classic templates) login, registration, lost password, reset password and checkout (**Tools > NWZ hCaptcha > Protected forms**).
- **Appearance**: visible or invisible widget, light or dark theme, normal or compact size, scale, alignment and spacing, with per-form overrides (**Tools > NWZ hCaptcha > Appearance**).
- **Whitelist and network**: IPs and CIDR ranges, a button to add the current IP, administrator exemption, Cloudflare detection and trusted proxies (**Tools > NWZ hCaptcha > Security and whitelist**).
- **Diagnostics**: environment, protection and network checks, and the optional log (**Tools > NWZ hCaptcha > Diagnostics**).

## License

NIBWOZ hCaptcha is free software: you can redistribute it and/or modify it under the terms of the [GNU General Public License](LICENSE) as published by the Free Software Foundation, either version 2 of the License, or (at your option) any later version (GPL-2.0-or-later). It is distributed in the hope that it will be useful, but without any warranty.

The bundled Manrope and Changa fonts are under the SIL Open Font License 1.1, compatible with the GPL; their license texts are in `assets/nibwoz-ui/fonts/`.

Copyright © 2026 Brinsley Aragão / NIBWOZ.

## Company

**NIBWOZ**: hosting, WordPress, domains, development and technical support.

- Website: [nibwoz.com](https://nibwoz.com/) · [About the company](https://nibwoz.com/sobre/)
- E-mail: [falecom@nibwoz.com](mailto:falecom@nibwoz.com)
- Support: [Knowledge base](https://central.nibwoz.com/knowledgebase) · [Open a ticket](https://central.nibwoz.com/submitticket.php?step=2&deptid=1)
- [Privacy policy](https://nibwoz.com/politica-de-privacidade/)

## Author

**Brinsley Aragão**, developer at NIBWOZ.

- GitHub: [@brinsleyparagao](https://github.com/brinsleyparagao)
