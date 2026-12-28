# Break Optimizer — iPhone local-first starter

This is a first working starter build, not yet the complete production app.

## Included
- Break dashboard and break records
- Product/shipping/target-profit calculator
- Customer names, addresses, and shipping notes
- JSON export and restore
- Browser-local storage; no server database or account

## Install on iPhone
A Progressive Web App must be served from a secure HTTPS address to be installable and support offline caching. Upload the contents of this folder to a static HTTPS host (for example, a private GitHub Pages repository), open its HTTPS URL in Safari, tap Share, then Add to Home Screen.

## Important data note
The data is stored in browser localStorage on that iPhone. It is not encrypted, synced, or automatically backed up. Export a JSON backup regularly and keep it somewhere safe. Do not use this starter for sensitive customer information until you have reviewed the security and privacy requirements.

## Next build items
- PYT team pricing allocation and team/player chase intelligence
- NFL/college conference/NIL team templates
- Claims, payments, shipping stacks, and shipment status
- Inventory, break-level expenses, and detailed reports
- Better backup workflow and optional device encryption
