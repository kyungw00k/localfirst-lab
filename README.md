# LocalFirst Lab

Tools that run on your device, not on someone else's server. No uploads, no subscription traps.

**Live demo:** https://kyungw00k.github.io/localfirst-lab/
**YouTube:** https://www.youtube.com/@LocalFirstLabHQ

## Fill & Sign PDF — 100% local

The first LocalFirst Lab experiment: a single web page that fills and signs a PDF
entirely inside your browser.

- Opens a PDF by drag & drop or file picker — the file never leaves your tab
- Detects AcroForm fields (text, checkbox, radio, dropdown) and rebuilds them as a web form
- Click-to-add text for flat or scanned forms with no fields
- Signature pad, placed where you click
- Optional flattening, then a local download
- Libraries are bundled locally — no third-party CDN requests

Verify the "0 bytes uploaded" claim yourself: open DevTools → Network tab,
reload, and fill a form. After the page and its libraries load, nothing is sent.

### Honest limitations

- XFA forms are not supported yet
- Encrypted PDFs may fail to open
- The signature is an image stamp, not a cryptographic digital signature
- Text in scripts the built-in PDF font cannot encode (e.g. Korean) is placed
  as a rendered image, so it won't appear in extracted form data

## About

LocalFirst Lab builds and tests local-first software and practical AI automation
for developers. Watch the experiments on
[YouTube](https://www.youtube.com/@LocalFirstLabHQ).
