# Shopify Global Localization Checklists (EU, UK, LATAM & APAC)

Developer reference checklists and Shopify Markets verification matrices covering tax rules, mandatory fiscal checkout fields, Google Consent Mode v2 / Customer Privacy API gating, and local payment rails across major Shopify expansion markets.

Curated by **[LW Era](https://lwera.com/)** — [International Cross-Border Shopify Plus Practice](https://lwera.com/solutions/international-cross-border-shopify/).

## Country & Compliance Guides

| Market | Key Payment Rails | Mandatory Compliance & Tax Highlights | Deep Technical Reference |
|---|---|---|---|
| **Germany & DACH** | Klarna Pay Later, SEPA, Sofort, Shop Pay | 19% / 7% MwSt, PAngV Grundpreis unit pricing, Impressum footer disclosure, **TDDDG + Consent Mode v2** | [Shopify Germany Setup Guide](https://lwera.com/blog/shopify-germany-impressum-klarna-mwst/) · [LW Era Germany](https://lwera.com/locations/germany/) |
| **Netherlands** | Native **iDEAL**, Riverty, PostNL | 21% / 9% BTW, KVK number footer check, PostNL parcel lockers & address fields | [Shopify Netherlands Guide](https://lwera.com/blog/shopify-netherlands-ideal-btw-postnl/) · [LW Era Netherlands](https://lwera.com/locations/netherlands/) |
| **France** | **Cartes Bancaires (CB)**, Alma 3x/4x, Mondial Relay | 20% TVA, CNIL opt-in parity (*Reject All = Accept All*), AGEC repairability / Mentions Légales | [Shopify France Setup Guide](https://lwera.com/blog/shopify-france-cartes-bancaires-mondial-relay-cnil/) · [LW Era France](https://lwera.com/locations/france/) |
| **Ukraine** | **LiqPay, WayForPay, Monobank**, Stripe export | Domestic UAH checkout + global USD/EUR Markets export, searchable **Nova Poshta** branch/poshtomat pickers | [Shopify Ukraine Guide](https://lwera.com/blog/shopify-ukraine-liqpay-wayforpay-nova-poshta-guide/) · [LW Era Ukraine](https://lwera.com/locations/ukraine/) |
| **Brazil** | **Pix QR, Boleto, 12x Parcelamento** | Mandatory **CPF / CNPJ** checkout validation, Correios / Melhor Envio CEP lookup, Bling / Tiny **NF-e** ERP sync | [Shopify Brazil Setup Guide](https://lwera.com/blog/shopify-brazil-pix-cpf-cnpj-parcelamento-correios/) · [LW Era Brazil](https://lwera.com/locations/brazil/) |
| **United Kingdom** | Shop Pay, Klarna, Apple Pay, Royal Mail / DPD | 20% UK VAT (£135 threshold rules), UK GDPR / PECR Consent Mode v2 | [LW Era United Kingdom](https://lwera.com/locations/united-kingdom/) |
| **Switzerland** | **TWINT**, PostFinance, Klarna | 8.1% CHF standard VAT, DE/FR/IT Shopify Markets subfolder parity | [LW Era Switzerland](https://lwera.com/locations/switzerland/) |
| **Italy, Spain & Sweden** | Satispay / Scalapay (IT), Bizum (ES), Swish (SE) | Italy **Codice Fiscale / SDI** B2C/B2B invoice fields, Canary Islands IVA exceptions | [IT/ES/SE Localization Guide](https://lwera.com/blog/shopify-italy-spain-iva-bizum-satispay-sdi/) |
| **Singapore & APAC** | PayNow QR, Atome, GrabPay | 9% Singapore GST (OVRV rules) + NZ 15% GST | [Singapore & APAC Guide](https://lwera.com/blog/shopify-singapore-apac-paynow-gst/) · [LW Era Singapore](https://lwera.com/locations/singapore/) |

## Pre-Launch Consent Mode v2 Verification (`EU / UK`)
1. Open an Incognito browser on an EU/UK IP and open DevTools **Network** before clicking *Accept*.
2. Verify `google-analytics.com` requests show `gcs=G100` (denied defaults) and zero non-essential cookies are set until explicit consent.
3. Read our full [Shopify Cookie Consent & Privacy Compliance Guide](https://lwera.com/blog/shopify-cookie-consent-privacy/).

## License
MIT License — LW Era ([lwera.com](https://lwera.com/))
