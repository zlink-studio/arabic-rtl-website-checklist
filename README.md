# Arabic (RTL) website checklist

A practical checklist and a small CSS starter for adding Arabic to an existing left-to-right website. Our own site is in both languages if you want to compare: [Arabic](https://gozlink.com/ar/) and [English](https://gozlink.com/en/).

Full article with examples: [Making a website Arabic: 10 details a mirror button gets wrong](https://gozlink.com/en/arabic-website-rtl-checklist/)

## Type

- [ ] `letter-spacing: 0` on all Arabic text. Arabic letters join; tracking breaks the joins.
- [ ] Headline line height around 1.3, body around 1.7–1.8.
- [ ] A font drawn for Arabic, checked at the same visual size as the Latin one.
- [ ] No `text-transform: uppercase` and no synthetic italics on Arabic.

## Direction

- [ ] `<html lang="ar" dir="rtl">` on the page itself, not on a wrapper.
- [ ] Logical properties (`margin-inline-start`, `inset-inline-end`, `text-align: start`).
- [ ] Arrows, breadcrumbs and steps mirrored. Clocks, play buttons and logos left alone.
- [ ] Phone numbers, prices, URLs and model codes wrapped in `dir="ltr"` or `<bdi>`.
- [ ] Carousels: swipe direction and arrow keys reversed.

## Local details

- [ ] One digit system per context (0123 or ٠١٢٣), agreed with a local reader.
- [ ] Hijri date from `Intl.DateTimeFormat('ar-SA-u-ca-islamic-umalqura')` where it helps.
- [ ] Imagery and patterns checked by someone from the region.

## Search and forms

- [ ] A separate URL per language, plus reciprocal `hreflang` tags including a self-reference.
- [ ] Titles, descriptions, alt text, form errors, emails and the 404 page translated.
- [ ] Email and website fields accept left-to-right typing inside an Arabic form.

## Starter CSS

[`rtl-starter.css`](rtl-starter.css) covers the type and direction basics above.

## Contributing

Corrections from Arabic readers and developers are welcome. Open an issue with the page, the browser and a screenshot.

Maintained by [ZLink Studio](https://gozlink.com/en/multilingual-websites/), a web studio building multilingual and Arabic websites. Text is licensed CC BY 4.0, code MIT.
