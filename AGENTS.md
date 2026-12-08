# Repository rules

- Never commit real trailer numbers, Dock records, shipment data, sticker details, location notes, photos, credentials, signing keys, or exported backups. Use fictional `DEMO-*` values in tests, screenshots, issues, and releases. Private visibility does not waive this rule.
- Keep the primary workflow fast: tire selection → pallet type → expected formula → match or adjust → save.
- Store capacity per tire and pallet type: Blue, Orange, or Wooden Pallet.
- Use `quantity per pallet × group size × group count + extra quantity` and show expected-versus-actual difference. Blue and Orange allow 4, 2, or 1. Wooden Pallet uses 1. Legacy Blue and Orange values without a group size use 4.
- Offline, single-user MVP. Do not add analytics, account login, or cloud synchronization without a new product requirement.
- Preserve browser local storage and Android WebView storage compatibility. Backup imports must be validated before replacing current data.
- Android release builds require the fixed project signing key. Never publish a debug-signed APK as a release or commit signing credentials.
- Run `npm test`, `npm run check`, Android release assembly, lint, and signing-certificate verification before publishing an APK. Do not claim physical-phone testing unless it was performed.
