# KeystoneQMS – webbplatsen

Öppen webbplats för KeystoneQMS. Statiska HTML-filer utan byggsteg.

| Fil | Visas på |
|---|---|
| `index.html`, `om-oss.html` | https://keystoneqms.se (svenska) |
| `en/index.html`, `en/about.html` | https://keystoneqms.com (engelska) |

- Varje sida har en språkknapp och `hreflang`-länkar till sin översättning. Ändras en sida på ena språket ska den andra uppdateras också.
- "Testa gratis" leder till `https://app.keystoneqms.se/signup?plan=<nivå>`.
- Kontaktformuläret skickar till `https://app.keystoneqms.se/contact/api` (systemet, från v0.6.5). Mottagaren finns bara i serverns inställningar.
- Priserna står direkt i prisavsnittet på `index.html` och `en/index.html` (sök på 2 400 / 2,400) och ska stämma med `lib/billing.js` i repot keystoneqms.
- Skärmbilderna ligger i `img/` och `en/img/` (samma filer, eftersom keystoneqms.com visar mappen `en/` som rot). De är tagna i KeystoneQMS med exempelbolaget Nordisk Medtech AB.
- Design (december 2026): mörk bakgrund #0e1217, ljusblå accent #8ab4f8, korallröd #ff6b5a för varningar, typsnittet Geist.
- **Publicering:** servern hämtar grenen `main` var femte minut. En sammanslagning till `main` räcker. `.md`-filer visas inte på webbplatsen.
