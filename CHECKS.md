# CHECKS.md

Last full check: **2026-10-11** (Europe/Paris), `2026-10-11T17:29:38Z`.\
Méthode : `curl -sI -L` (statut final) puis `GET` (User-Agent navigateur) pour statut, title/H1 et citations ; API GitHub en lecture (`gh api`) : `stargazers_count`, `pushed_at`, `license.spdx_id`, `releases/latest`, description, redirections.\
ZIP FeRD **non téléchargé**. ZIP FNFE **non ouvert** (gate e-mail).

Le nom `awesome-einvoicing/awesome-einvoicing` est **404** ce run ; search API `q=awesome-einvoicing` → `total_count: 1` (`facturxapi/awesome-einvoicing`, ce dépôt).

« Vit encore ? » = release/tag/commit daté, ou page officielle datée 2026.  
Seuil d’alerte : archived, 404, README d’une ligne, last push > 18 mois.

Relevé précédent : 18 août 2026 (voir « Deltas vs 18 août 2026 »).

Relevé partiel **2026-10-18** (`2026-10-18T11:01:53Z`, lignes `facturxapi` à `2026-10-18T14:04:35Z`) : lignes touchées par la publication EN16931 1.3.17 seulement (voir « Deltas vs 11 oct. 2026 »).

---

## Table

| URL | HTTP | Date fetch | Licence | Vit encore ? | Citation courte |
|---|---|---|---|---|---|
| https://www.nuget.org/packages/Facturely.XmlServer | 200 | 22 déc. 2026 | propriétaire (EULA : https://www.nuget.org/packages/Facturely.XmlServer/1.0.6/license — « This Agreement applies to business customers only. The Software is not offered to consumers. ») | oui — release 1.0.6 publiée 2026-12-21 (1.0.1 le 2026-12-09) ; legal notice https://facturely.io/ (pied de page : Vort Software LLC, 605 Geddes Street, Wilmington, DE 19805, USA) | description NuGet « XRechnung, Peppol BIS Billing 3.0, UBL and CII invoices and credit notes to PDF and to Factur-X / ZUGFeRD (PDF/A-3). Built-in invoice templates in 9 languages, payment QR codes, Order-X, PDF/UA-1 / UA-2 » ; « Without a license key: evaluation output, the first 3 pages as images with a trial mark. » ; tarifs https://facturely.io/ : Developer « Free 30-day evaluation license, non-production » ; Server « €1,990 /server/year » ; « Prices exclude VAT. » ; échantillons open source https://github.com/Vort-Software/facturely-samples ; entrée proposée par son opérateur |
| https://e-rechnung-werkzeug.de/validator/ | 200 | 22 déc. 2026 | propriétaire (outil gratuit) | oui — page en ligne 2026-12-23 ; Impressum https://e-rechnung-werkzeug.de/impressum (200) : Johannes Ernst, Butzbach | H1 « XRechnung Validator: E-Rechnung kostenlos prüfen » ; « Die Prüfung läuft vollständig in Ihrem Browser » ; « Ist das der offizielle KoSIT-Validator? Nein. » ; version hors ligne payante « Offline-Version (Etsy) », page d'accueil « Einmal kaufen, kein Abo. », prix affiché sur Etsy (https://www.etsy.com/listing/4644233611, non relevé) ; liens d'affiliation marqués « Anzeige » ; relu le 23 déc. 2026 ; entrée proposée par son opérateur (#78) |
| https://euinvoiceapi.com/validator | 200 | 14 déc. 2026 | propriétaire (service commercial ; validateur gratuit) | oui — page en ligne 2026-12-14 ; Impressum https://euinvoiceapi.com/imprint (MZ Art-Dev Mateusz Zastawny, ul. Kazimierza Morawskiego 5/127, 30-102 Kraków, Pologne) | H1 « Free XRechnung Validator for XML and ZUGFeRD PDF » ; « No account or API key required. » ; « Maximum size: 2 MB. » ; « 3 validations per IP » ; packs de crédits sur la page d'accueil : Starter « €29 » « 1,000 credits », Scale « €249 » « 25,000 credits », « No subscription; credits do not expire. » ; relu le 14 déc. 2026 ; entrée proposée par son opérateur (#66) |
| https://belegtresor.com/ | 200 | 11 déc. 2026 | MIT ([GitHub](https://github.com/Santoro-Capital-UG/belegtresor)) ; Pro commercial | oui — page en ligne 2026-12-11 ; Impressum https://belegtresor.com/impressum (Santoro Capital UG (haftungsbeschränkt), Halstenbek, HRB 14666 PI) | H1 « ZUGFeRD & XRechnung sicher prüfen. Direkt im Browser. » ; Einzelprüfung « 0 € dauerhaft kostenlos » ; Kanzlei & KMU Pro « 24 € / Jahr (zzgl. MwSt.) » ; `/pricing.md` 200 (Pro « one-time annual license via Gumroad ») ; `/llms.txt` 200 ; meta CSP `connect-src 'none'` ; Impressum avec adresse (Im Wiesengrund 23, 25469 Halstenbek) relu le 12 déc. 2026 ; entrée proposée par son opérateur (#62) |
| https://lightningpdf.dev/tools/zugferd-validator | 200 | 11 déc. 2026 | propriétaire (service commercial) | oui — page en ligne 2026-12-11 ; legal notice https://lightningpdf.dev/legal-notice (Munyala Eliud, Nairobi, Kenya) | H1 « ZUGFeRD / Factur-X Validator » ; meta description « Validate a ZUGFeRD or Factur-X invoice, XML or hybrid PDF, against the EN 16931 business rules. Instant results, no signup. » ; docs https://lightningpdf.dev/docs/e-invoicing : « 23 EN 16931 business rules », « not the full official rule set » ; relu le 13 déc. 2026 ; opérateur personne physique : nom, ville, pays et e-mail sur la page légale ; entrée proposée par son opérateur (#63) |
| https://invoxapi.de/ | 200 | 7 déc. 2026 | propriétaire (service commercial) | oui — page en ligne 2026-12-07 ; Impressum https://invoxapi.de/?page=impressum (FineLuxury UG (haftungsbeschränkt), Vörstetten) | H1 « E-Rechnung prüfen – XRechnung & ZUGFeRD validieren » ; `/e-invoicing/de/preise` 200 : Free Developer « 100 (= 500 Credits) + 50 XML-Erstellungen, ohne Karte », « Bezahlte Tarife ab Starter für 4,90 €/Monat netto » ; `/openapi.json` 200 ; relu le 22 déc. 2026 ; entrée proposée par son opérateur (#59) |
| https://github.com/ConnectingEurope/eInvoicing-EN16931 | 200 | 18 oct. 2026 | EUPL 1.2 (`LICENSE.txt`) ; API `NOASSERTION` | oui — push 2026-10-12 ; stars 261 ; not archived | description API « Validation artefacts for the European eInvoicing standard EN 16931 » ; `releases/latest` = `validation-1.3.17` (2026-10-12T12:28:45Z) |
| https://raw.githubusercontent.com/ConnectingEurope/eInvoicing-EN16931/master/README.md | 200 | 18 oct. 2026 | (même dépôt) | oui | « This repository does not contain eInvoicing-EN16931 rules for any CIUS. » |
| https://raw.githubusercontent.com/ConnectingEurope/eInvoicing-EN16931/master/LICENSE.txt | 200 | 18 oct. 2026 | EUPL 1.2 | — | « Licensed under European Union Public Licence (EUPL) version 1.2. » |
| https://github.com/ConnectingEurope/eInvoicing-EN16931/releases/tag/validation-1.3.17 | 200 | 18 oct. 2026 | EUPL 1.2 (body) | oui — 2026-10-12 ; `releases/latest` | assets `en16931-cii-1.3.17.zip`, `en16931-ubl-1.3.17.zip` ; notes : #499 à #525, dont #519 (renommage IGIC `BR-AF` / IPSI `BR-AG` ; mesuré sur les XSLT : IGIC → `BR-IP` en CII mais `BR-IG` en UBL, IPSI l'inverse) |
| https://github.com/ConnectingEurope/eInvoicing-EN16931/releases/tag/validation-1.3.16 | 200 | 18 oct. 2026 | EUPL 1.2 (body) | oui — 2026-04-13 ; plus `releases/latest` | assets `en16931-cii-1.3.16.zip`, `en16931-ubl-1.3.16.zip` |
| https://api.github.com/repos/ConnectingEurope/eInvoicing-EN16931 | 200 | 18 oct. 2026 | `NOASSERTION` | push 2026-10-12 ; stars 261 | idem description |
| https://ec.europa.eu/digital-building-blocks/sites/spaces/DIGITAL/pages/467108974/Registry+of+supporting+artefacts+to+implement+EN16931 | 200 | 18 oct. 2026 | n/a (page Commission) | oui | « (latest versions) – EN16931 Validation artefacts for UBL 2.1 - version 1.3.17 – EN16931 Validation artefacts for CII 16b - version 1.3.17 » ; « 15 /11/26 \| Published: 12/10/26 » |
| https://fnfe-mpe.org/factur-x/ | 200 | 11 oct. 2026 | non publiée (gate e-mail) | oui — « Le 4 août 2026 » | « Factur-X 1.09.2 et ZUGFeRD 2.5.2 » ; « Merci de renseigner votre email pour le téléchargement » |
| https://fnfe-mpe.org/ressources/ | 200 | 11 oct. 2026 | n/a (page) | oui — 30 juin / 4 septembre 2026 | XP Z12-012 1.4.0 ; « Version 1.4.0 des schematrons » (fix04 du 4 septembre) ; fichier `2026_09_04_FNFE_SCHEMATRONS_FR_CTC_V1.4.0.04.zip` |
| https://xeinkauf.de/xrechnung/ | 200 | 12 nov. 2026 | n/a (page KoSIT) | oui — Vorversion XRechnung 4.0 « Im September 2026 » | title « XRechnung \| XStandards Einkauf » ; « Spezifikation XRechnung Version 3.0.2 » ; « XRechnung 3.0 wird daher bis mindestens 31.07.2027 in Kraft bleiben » |
| https://www.ferd-net.de/ | 200 | 11 oct. 2026 | n/a (page) | oui — 04.08.2026 | « ZUGFeRD 2.5.2 veröffentlicht » ; « Eschborn \| Paris, 04.08.2026 » |
| https://www.ferd-net.de/standards/zugferd | 200 | 11 oct. 2026 | n/a (page) | oui | « kostenfrei verfügbares […] Datenformat » ; base « Norm EN16931 » |
| https://www.ferd-net.de/download-zugferd | 200 | 11 oct. 2026 | n/a ; ZIP non fetché | oui — Infopaket 04.08.2026 | Direktdownload 27.94 MB (DE) / 28.98 MB (EN) — **octets non téléchargés** |
| https://github.com/fnfempe/France_RFE | 200 | 11 oct. 2026 | Apache-2.0 | oui — release 2026-09-04 ; push 2026-09-04 | release `v1.4.0.04` ; aucun asset déposé (archives source seulement) |
| https://raw.githubusercontent.com/fnfempe/France_RFE/main/README.md | 200 | 11 oct. 2026 | (même dépôt) | oui | « Validation Artefact for France CTC e-invoicing mandate » |
| https://raw.githubusercontent.com/fnfempe/France_RFE/main/LICENSE | 200 | 11 oct. 2026 | Apache-2.0 | — | texte Apache 2.0 |
| https://api.github.com/repos/fnfempe/France_RFE/releases/latest | 200 | 11 oct. 2026 | — | oui | `FNFE_RFE_INVOICE_1.4.0.04` ; `published_at` 2026-09-04T22:42:01Z ; notes « V1.4.0.04 - Fix04 - corrections (made also on Schematrons « Warning » when present): » |
| https://www.boutique.afnor.org/fr-fr/norme/xp-z12012/formats-et-profils-des-messages-factures-et-statuts-de-cycle-de-vie-constit/fa301169/601641 | 200 | 11 oct. 2026 | copyright AFNOR | oui — « juin 2026 » « En vigueur » | « Consultation gratuite » ; corps **non relu** |
| https://www.impots.gouv.fr/je-consulte-la-liste-des-plateformes-agreees | 200 | 11 oct. 2026 | n/a (page .gouv) | oui — **modifié le 22/09/2026** (17/08 au run 18/08) | « Publié le 30/07/2024, modifié le 22/09/2026 » |
| https://www.impots.gouv.fr/professionnel/questions/dans-le-cadre-de-la-reforme-de-la-facturation-electronique-comment-devrais | 200 | 11 oct. 2026 | n/a | oui | « À compter du 1er septembre 2026 » ; « septembre 2027 » **absent** |
| https://entreprendre.service-public.fr/actualites/A15683 | 301 → 200 | 11 oct. 2026 | n/a | oui | redirige vers `entreprendre.service-public.gouv.fr` (hors fiches README) |
| https://www.getfacturx.com/ | 200 (HEAD et GET) | 11 oct. 2026 | n/a | oui | H1 « Créez, envoyez et recevez vos factures Factur-X, sans ERP » ; CTA « 4 utilisations gratuites par jour » **absent** ce run |
| https://www.getfacturx.com/validate | 200 | 11 oct. 2026 | n/a | oui | title « Factur-X Validator : validateur Factur-X gratuit en ligne » ; H1 « Validateur Factur-X gratuit en ligne » |
| https://facturevalide.fr/ | 200 | 11 oct. 2026 | n/a | oui | « Gratuit pendant le lancement » ; « Sans limite · Sans carte bancaire » |
| https://facturevalide.fr/valider-facture-electronique.html | 200 | 11 oct. 2026 | n/a | oui | « 10 vérifications/jour » (meta description) ; « 31 points de contrôle » |
| https://facturevalide.fr/tarifs | **404** | 11 oct. 2026 | — | page morte | inchangé |
| https://facturevalide.fr/tarifs.html | **404** | 11 oct. 2026 | — | page morte | inchangé |
| https://thelawin.dev/ | 200 | 11 oct. 2026 | n/a | oui | H1 « The E-Invoicing Engine » ; libellés Factur-X 1.0.8 / ZUGFeRD 2.4 |
| https://thelawin.dev/pricing | 200 | 11 oct. 2026 | n/a | oui | Sandbox €0 ; Starter €9.50/month ; Pro €24.50/month ; « Beta pricing: 50% off » |
| https://thelawin.dev/fr/factur-x-validator | 200 | 11 oct. 2026 | n/a | oui | H1 « Factur-X Validator » |
| https://services.sorgera.com/germany/validator | 200 | 12 déc. 2026 | n/a (service web) | oui | H1 « Germany ZUGFeRD & XRechnung Validator » ; « Validate ZUGFeRD / Factur-X CII, UBL 2.1, and Hybrid ZUGFeRD PDFs against UN/CEFACT XSD, EN 16931 Schematron, and German XRechnung rules (BR-DE) » ; « Interactive checks on this page are free. » ; relu le 12 déc. 2026 ; entrée proposée par son opérateur (#54) |
| https://services.sorgera.com/pricing | 200 | 12 déc. 2026 | n/a | oui | Free `€0` « forever » (« Browser validation (up to 10 files) », « 25 free credits on signup (up to 8 clean PDFs) ») ; Office `€19 / month` « 100 clean PDFs per month » ; Office Pack `€29` « 150 clean PDFs over 365 days » ; Developer API `€99 / month` « 1,200 credits / month (up to 400 PDFs) » ; ERP API `€249 / month` « 6,000 credits / month (up to 2,000 PDFs) » (au 3 déc. : Micro / Trial `€9` / month) |
| https://services.sorgera.com/terms | 200 | 12 déc. 2026 | n/a | oui | « Sorgera Yazılım Teknolojileri Anonim Şirketi », `info@sorgera.com` ; « Registered Postal Address: » « Canan Business, Küçükbakkalköy Mah. Kocasinan Cad. Selvili Sk. No:4 Kat:11 Numara:73-74, Ataşehir, İstanbul, Türkiye » (même adresse sur /privacy et /contact, publiée le 11 déc. 2026) ; prix « exclude applicable VAT or sales taxes unless explicitly stated otherwise » |
| https://xmlvalid.com/schematron-validator | 200 | 21 oct. 2026 | n/a | oui | H1 « Schematron validator for e-invoices » ; « EN 16931 1.3.17 » ; « Nothing is uploaded » ; entrée proposée par son auteur (#20) |
| https://xmlvalid.com/pricing | 200 | 21 oct. 2026 | n/a | oui | Free « $0 forever » ; Pro « $290 per year » |
| https://xrechnungsportal.halloneuna.at/ | 200 | 2 nov. 2026 | n/a (closed source) | n/a | H1 « XRechnung erstellen – direkt im Browser » ; badge « XRechnung 3.0 · EN 16931 · KoSIT-geprüft » ; FAQ « Die erzeugten Dateien wurden mit dem KoSIT-Prüfwerkzeug (Validator) für XRechnung 3.0.2 getestet. » (sous le formulaire : « … (Validator) (XRechnung 3.0.2) getestet. ») ; « Basis 0 € » ; « Das Basis-Werkzeug bleibt gratis – ohne Konto, ohne Limit » ; « XRechnung Plus » « 5 € / Monat », « E-Rechnung Start » « 9 € / Monat », « E-Rechnung Pro » « 29 € / Monat » ; « Alle Stufen: monatlich kündbar, keine Zusatzfunktionen » ; entrée proposée par son opérateur (#33) |
| https://annehmbar.com/ | 200 | 24 oct. 2026 | n/a | oui — config v2026-08-31 | H1 « XRechnung und ZUGFeRD prüfen: Wird Ihre Rechnung angenommen? » ; marque « Annehmbar » ; « Regeländerungs-Alarm 0 € bis 31.12.2026, danach 19 € / Monat » ; `/api/rules` → `"config": "v2026-08-31"` ; ancienne adresse `xrechnung.jestr.ai` → 301 ; entrée proposée par son opérateur (#7) |
| https://www.b2brouter.net/fr/factur-x-validator/ | 200 | 11 oct. 2026 | n/a | oui | title « […] conforme et gratuit » (leur title) |
| https://www.b2brouter.net/fr/tarifs/ | 200 | 11 oct. 2026 | n/a | oui | Basic 0 eur / à vie ; Professional 110 eur / an + TVA ; Business 300 eur / an + TVA |
| https://beleq.jianlanzhiwei.com/validator/?lang=de | 200 (GET) | 11 déc. 2026 | n/a (service web) | oui | title « Kostenloser ZUGFeRD 2.3 & XRechnung 3.0 Validator (KoSIT 1.6.3) — Beleq » ; H1 « Kostenloser ZUGFeRD 2.3 (PDF & XML) & XRechnung 3.0 Online-Validator » ; « (max. 4 MB) » / « (max. 512 KB) » ; aucun prix sur la page du validateur ; `GET https://beleq-app.jianlanzhiwei.com/api/public/validate-xml` → 200 `"kositVersion":"1.6.3"` ; app Shopify publiée : https://apps.shopify.com/beleq-zugferd-datev-xml → 200 (et `?locale=de` → 200) ; `/de/` 200 : « 29 $ / Monat · 14 Tage gratis » (100 B2B-XML / Monat), « 59 $ / Monat · 14 Tage gratis » (1.000) ; `/de/demo/` 200 (lien direct Shopify App Store) ; Impressum https://beleq.jianlanzhiwei.com/privacy 200 (Hangzhou Jianlan Zhiwei Technology Co., Ltd., Hangzhou, China ; représentant nommé) ; entrée proposée par son opérateur (#50), mise à jour lors de la publication Shopify |
| https://checkxrechnung.com/ | 200 (GET) | 29 nov. 2026 | n/a (service web) ; MCP server repo MIT (API license.spdx_id) | oui | title « E-Rechnung prüfen – XRechnung & ZUGFeRD Validator kostenlos » ; H1 « XRechnung & ZUGFeRD prüfen – kostenlos » ; `POST /v1/validate` ; « kostenlos (500 pro Monat mit kostenlosem API-Key, ohne Key 50 pro IP und UTC-Tag) » ; « API Pro kostet €19/Monat für 5.000 Prüfungen pro Monat mit X-API-Key » ; « monatlich kündbar » ; ancienne liste d’attente « API / Batch ab €79/Monat » retirée de la page ; npm `xrechnung-validator-mcp` 0.2.1 ; entrée proposée par son opérateur (#27), mise à jour par l’opérateur (#49) ; Impressum : Bobook Limited, Dublin |
| https://coretool.de/e-rechnung-pruefen | 200 | 28 oct. 2026 | n/a | oui | « Kostenlos · ohne Anmeldung · Datei wird nicht gespeichert » ; « 3 Rechnungen pro Monat gratis » ; « Solo-Tarif 9 €/Monat inkl. MwSt. » ; entrée proposée par son opérateur (#28) |
| https://coretool.de/e-rechnung-api | 200 | 28 oct. 2026 | n/a | oui | title « E-Rechnungs-API für Entwickler – XRechnung & ZUGFeRD per API prüfen » ; « 3 Prüfungen kostenlos je Konto » |
| https://e-rechnung-api.fly.dev/ | HEAD **405** / GET **200** | 11 oct. 2026 | n/a | oui | H1 « ZUGFeRD & Factur-X API für Entwickler » ; Test 0€, Prepaid 10€ / 100 Dok. |
| https://e-rechnung-api.fly.dev/validator | HEAD **405** / GET **200** | 11 oct. 2026 | n/a | oui | title « Kostenloser ZUGFeRD & XRechnung Validator (EN 16931) \| E-Rechnung online prüfen » |
| https://erechnungok.de/ | 200 | 21 nov. 2026 | n/a (page) ; samples repo CC0-1.0 | oui | title « XRechnung Validator – kostenlos prüfen \| E-Rechnung OK » ; meta « Ihre Datei bleibt im Browser » ; /zugferd-validator/ 200 ; /e-rechnung-erstellen/ 200 ; /lizenzen#methodik 200 ; Impressum https://erechnungok.de/impressum 200 (Dilkhush Meena, Rajasthan, Indien) ; entrée proposée par son opérateur (#46) |
| https://erechnung.vedacta.com/ | 200 | 29 oct. 2026 | n/a | oui | title « E-Rechnung prüfen: XRechnung- und ZUGFeRD-Validator, kostenlos » ; « Sie werden in Ihrem Browser geprüft und nicht hochgeladen » ; « 29 € einmalig, inkl. USt. » ; entrée proposée par son opérateur (#32) |
| https://erechnungs-validator.de/ | 200 | 3 déc. 2026 | n/a | oui | title « E-Rechnungs-Validator: XRechnung & ZUGFeRD kostenlos prüfen » ; « Kostenlos und ohne Anmeldung, bis zu 100 Prüfungen pro Tag » (`/llms.txt`) ; FAQ « optional gibt es kostenpflichtige Zusatzangebote » ; Impressum https://erechnungs-validator.de/impressum/ 200 (PG Consulting Unternehmens- und DV-Organisations-Beratung GmbH, Appel) ; relu le 4 déc. 2026 ; entrée proposée par son opérateur (#55) |
| https://factusur.com/ | 200 (HEAD et GET) | 26 oct. 2026 | n/a | oui | title « Factur-X gratuit : convertir une facture PDF en Factur-X » ; H1 « Transformez votre facture PDF en Factur-X, en 2 minutes » ; « Factusur n'est pas une plateforme agréée (PA) et ne transmet pas vos factures » ; entrée proposée par son éditeur (#25) |
| https://factusur.com/verifier-factur-x | 200 (HEAD et GET) | 26 oct. 2026 | n/a | oui | title « Vérifier un Factur-X gratuitement — Factusur » ; « Gratuit, sans inscription » ; « PDF uniquement · 10 Mo max. » |
| https://factusur.com/tarifs | 200 (HEAD et GET) | 28 oct. 2026 | n/a | oui | 5 paliers : Gratuit « 0 € » « 3 conversions / mois » ; Starter « 3,90 € /mois » « 10 conversions / mois » ; Essentiel « 6,90 € /mois » « 30 conversions / mois » ; Pro « 13,90 € /mois » « 100 conversions / mois » ; Business « 26,90 € /mois » « 500 conversions / mois » ; « Tous les prix sont indiqués en euros TTC (TVA 20 % incluse). » |
| https://formatx.fr/ | 200 | 11 oct. 2026 | n/a | oui | title « FormatX - Convertir PDF en Factur-X gratuitement \| Facture électronique conforme » ; schema.org `"price":"0"` EUR |
| https://formatx.fr/api-docs | 200 | 11 oct. 2026 | n/a | oui | « Aucun quota mensuel, aucune facturation. » ; « 60 requêtes/minute » ; quotas Free 10 / Pro 100 / Business 500 **absents** |
| https://facturx-validator.fr/ | 200 | 11 oct. 2026 | n/a ; « open source » sans lien de dépôt | oui | H1 « Vérifiez vos factures Factur-X gratuitement » ; « Outil gratuit et open source » |
| https://facturx-validator.fr/verifier | 200 | 11 oct. 2026 | n/a | oui | « Fichier PDF uniquement (max. 10 Mo) » ; profils Minimum, Basic, EN16931, Extended |
| https://invoicein.peculiar.systems/ | 200 | 11 oct. 2026 | service : non publiée ; exemples MIT (github.com/peculiar-systems/invoicein-examples) | oui — page « Beta pricing » | « Every e-invoice you receive, as one JSON. » ; Free €0 100 invoices ; Starter €29 ; Growth €99 ; Scale €399 |
| https://invoicein-api.peculiar.systems/docs | HEAD **405** / GET **200** | 11 oct. 2026 | n/a | oui | référence API (lien README) |
| https://normapi.com/en/validator | 200 | 24 nov. 2026 | n/a (service web) | oui — ruleset v2026-08-31 | title « XRechnung validator & ZUGFeRD validator – free online check » ; « Your file is processed in memory on a server in Germany and discarded immediately. » ; Impressum https://normapi.com/en/legal-notice 200 ; Impressum DE https://normapi.com/de/impressum 200 (même nom et adresse) ; entrée proposée par son opérateur (#4, puis #48) |
| https://normapi.com/en/pricing | 200 | 24 nov. 2026 | n/a | oui | « As of 12 November 2026 · all prices net » ; Validator « €0 » « No sign-up, fair-use limit » ; Starter « €19 per month » « 500 generated invoices per month — beyond that a stop until the month ends » « XRechnung (UBL, CII) and ZUGFeRD PDF from JSON » ; Business « €49 per month » « 2,500 generated invoices per month » ; Scale « €149 per month » « 10,000 generated invoices per month » + « €0.02 per invoice, with a cap » ; Volume « €599 per month · 12-month term » « 900,000 generated invoices a year » « Individual contract and SLA » ; remesurée le 24 nov. 2026 (citations complétées par les mainteneurs, #48) ; https://normapi.com/en/terms 200 : « directed exclusively at businesses » |
| https://valinvo.bmk-hub.com/ | 200 | 29 oct. 2026 | n/a (service web) | oui | H1 « XRechnung and Peppol e-invoices from one JSON call » ; « The online validator on this page is free and needs no account or API key. » ; Free « 2 invoices / day to try the API, no key needed » ; Starter « €29 / month » ; entrée proposée par son opérateur (#31) ; relu le 11 déc. 2026 pour #57 : H1 « XRechnung, ZUGFeRD and Peppol e-invoices from one JSON call » ; « 100 documents / month with a free key » ; Starter « €9 » (« 1,200 documents ») à Partner « €159 » (« 100,000 ») ; « For business customers only. Prices in EUR, excluding VAT. » ; « write to us for early access » |
| https://www.mustangproject.org/ | 200 | 11 oct. 2026 | Apache-2.0 (dépôt) | oui — 25.08.2026 | « Mustangproject 2.26.0 was released on 25.08.2026 » ; support ZUGFeRD 2.5.2 (note 2.25.0) |
| https://www.mustangproject.org/commandline/ | 200 | 11 oct. 2026 | — | oui | section Validate ; `Mustang-CLI-2.26.0.jar` |
| https://www.mustangproject.org/use/ | 200 | 11 oct. 2026 | — | oui | HEAD 200 |
| https://github.com/horstoeko/zugferd | 200 | 11 oct. 2026 | MIT | oui — push 2026-10-02 ; stars 437 ; release `v1.0.132` (2026-08-30) | description « ZUGFeRD/XRechnung/Factur-X Library » ; README names `horstoeko/invoicesuite` as « The official successor » |
| https://api.github.com/repos/horstoeko/zugferd | 200 | 11 oct. 2026 | MIT | oui | idem |
| https://github.com/Quittio/quittio | 200 | 13 nov. 2026 | MIT (`LICENSE`) ; API `NOASSERTION` | oui — push 2026-11-12 ; stars 41 ; not archived ; release `v1.0.0` (2026-10-27) | description API « E-invoicing for PHP and Laravel (E-Rechnung): create, validate and read ZUGFeRD/Factur-X, XRechnung, UBL and Peppol BIS invoices based on EN 16931. Open source, MIT. » ; https://quittio.dev/preise 200 (16 nov. 2026) : « quittio/managed » payant, « Early Access » ; Impressum https://quittio.dev/impressum 200 (Niklas Forst – Softwareentwicklung, Ettinghausen) ; entrée proposée par son opérateur (#41) |
| https://api.github.com/repos/Quittio/quittio | 200 | 13 nov. 2026 | API `NOASSERTION` | oui | idem |
| https://github.com/kadour-ia/Facturx-lire | 200 | 11 oct. 2026 | MIT (`LICENSE`, ajouté le 11/10 ; API `license.spdx_id` = `MIT`) | oui — push 2026-10-11 ; stars 0 ; not archived ; pas de release (`releases/latest` 404) | description API « Lire en clair une facture électronique reçue (Factur-X, ZUGFeRD, CII, UBL) — gratuit, 100% local. Réforme 2026. » ; README « Transparence » : écrit et maintenu par un agent d'IA autonome (déclaré) |
| https://github.com/ZUGFeRD/mustangproject | 200 | 11 oct. 2026 | Apache-2.0 | oui — push **2026-10-10** ; stars **480** ; release `core-2.26.0` (2026-08-25) | description API Factur-X/ZUGFeRD |
| https://github.com/akretion/factur-x | 200 | 11 oct. 2026 | API `NOASSERTION` ; `LICENSE.txt` BSD 3-clause | oui — push 2026-10-09 ; stars 310 ; release `7.5` (2026-10-09) |  |
| https://raw.githubusercontent.com/akretion/factur-x/master/LICENSE | **404** | 11 oct. 2026 | — | — | vrai fichier = `LICENSE.txt` |
| https://raw.githubusercontent.com/akretion/factur-x/master/LICENSE.txt | 200 | 11 oct. 2026 | BSD 3-clause | — |  |
| https://github.com/pretix/python-drafthorse | 200 | 11 oct. 2026 | Apache-2.0 | oui — push 2026-06-02 ; stars 179 | description API « Pure-python ZUGFeRD implementation » ; **pas de release** (`releases/latest` 404) |
| https://github.com/stephanstapel/ZUGFeRD-csharp | 200 | 11 oct. 2026 | Apache-2.0 | oui — push 2026-10-09 ; stars 395 ; release `18.0.1` (2026-10-09) | README « My maintenance of this project will end on November 30, 2026. » ; FactoorSharp « the commercial successor » |
| https://raw.githubusercontent.com/stephanstapel/ZUGFeRD-csharp/master/LICENSE | **404** | 11 oct. 2026 | — | — | vrai fichier = `LICENSE.txt` |
| https://github.com/phax/phive | 200 | 18 oct. 2026 | Apache-2.0 | oui — push 2026-10-08 ; stars 77 ; release `v12.2.0` (2026-09-28) ; not archived | description API « Generic business document validation engine » ; README : règles dans un dépôt séparé |
| https://github.com/phax/phive-rules | 200 | 18 oct. 2026 | API `NOASSERTION` ; README « The Java code in this project is licensed under the Apache 2 license. » | oui — push 2026-10-17 ; stars 52 ; release `v4.6.3` (2026-09-30) ; not archived | modules `phive-rules-en16931`, `phive-rules-xrechnung`, `phive-rules-zugferd` ; artefacts de validation sous licences propres (`NOTICE` par module) |
| https://github.com/phax/phorm | 200 | 18 oct. 2026 | Apache-2.0 | oui — push 2026-10-18 ; stars 32 ; release `v2.2.11` (2026-09-30) ; not archived | description API « Phorm - Business Document Validation Service » ; README « accessible by API only » |
| https://github.com/phax/en16931-cii2ubl | 200 | 18 oct. 2026 | Apache-2.0 | oui — push 2026-10-08 ; stars 47 ; release `v4.0.2` (2026-10-07) | CII D16B → UBL 2.1 ; CII D25A → UBL 2.5 |
| https://github.com/phax/en16931-purifier | 200 | 18 oct. 2026 | Apache-2.0 | oui — push 2026-10-08 ; stars 1 ; release `v1.1.0` (2026-09-06) | « this project is not a converter » |
| https://github.com/phax/en16931-ubl2cii | 200 | 18 oct. 2026 | Apache-2.0 | oui — push 2026-10-08 ; stars 10 ; release `v3.0.1` (2026-10-07) | UBL 2.1 → CII D16B ; UBL 2.5 → CII D25A |
| https://github.com/phax/kaltblut | 200 | 18 oct. 2026 | Apache-2.0 | oui — push 2026-10-18 ; stars 6 ; release `v0.9.5` (2026-08-09) ; not archived | description API « Java library helping you to handle ZUGFeRD invoices » ; PDF/A-3 via veraPDF ; XML-side rules hors périmètre |
| https://github.com/phax/ph-cii | 200 | 18 oct. 2026 | Apache-2.0 | oui — push 2026-10-08 ; stars 15 ; release `v4.1.3` (2026-09-22) | D16A.1, D16B, D22B, D25A |
| https://github.com/phax/ph-redact | 200 | 18 oct. 2026 | Apache-2.0 | oui — push 2026-10-09 ; stars 3 ; release `v1.1.0` (2026-09-08) | description API « Simple eInvoice Anonymizer » ; anonymiseur XSLT UBL / CII |
| https://github.com/phax/ph-ubl | 200 | 18 oct. 2026 | Apache-2.0 | oui — push 2026-10-17 ; stars 141 ; release `v10.2.1` (2026-08-27) | UBL 2.0 à 2.5 |
| https://github.com/phax/phlox | 200 | 5 nov. 2026 | Apache-2.0 | oui — push 2026-11-04 ; stars 7 ; release `v0.6.1` (2026-11-04) ; not archived | description API « EN 16931 eInvoicing Visualization in HTML and PDF » ; README « No validation: phlox only visualizes. » ; entrée proposée par son auteur (#35) |
| https://millhousedata.com/xrechnung-viewer/ | 200 | 23 déc. 2026 | n/a (page) | oui — page en ligne 2026-12-23 ; Impressum https://millhousedata.com/xrechnung-viewer/impressum-quellen/ (200) : « betrieben von Andrea Simionato (Venezia, Italien) », e-mail | title « XRechnung & ZUGFeRD Viewer (100 % im Browser, ohne Upload) » ; H1 « XRechnung & ZUGFeRD Viewer — 100 % lokal im Browser » ; « 100 % lokal in Ihrem Browser — es werden 0 Bytes auf externe Server hochgeladen (DSGVO-konform, ohne Registrierung). » ; aucun prix sur la page ; relu le 23 déc. 2026 ; entrée proposée par son opérateur (#75) |
| https://github.com/phax/zugferd-to-peppol-bis | 200 | 5 nov. 2026 | Apache-2.0 | oui — dépôt créé le 2026-11-04 ; push 2026-11-04 ; stars 1 ; release `v1.0.0` (2026-11-04) ; not archived | description API « Convert a valid ZUGFeRD invoice to a valid Peppol BIS Billing invoice » ; ZUGFeRD / Factur-X → Peppol BIS Billing 3 UBL ; entrée proposée par son auteur (#35) |
| https://github.com/NaluKit/paniolo | 200 | 1 déc. 2026 | Apache-2.0 | oui — dépôt créé le 2026-11-01 ; push 2026-12-01 ; stars 1 ; release `1.3.0` (2026-11-29) ; not archived | description API « Java library for creating, reading, validating, and visualizing electronic invoices, supporting XRechnung, ZUGFeRD/Factur-X, UBL, and CII. » ; entrée proposée par son auteur (#52) |
| https://github.com/Antoine-Collard/facturx-laravel-rust | 200 | 4 déc. 2026 | MIT | oui — dépôt créé le 2026-12-02 ; push 2026-12-04 ; stars 2 ; release `v0.5.2` (2026-12-04) ; not archived | description API « French e-invoicing for Laravel Rust: Factur-X / ZUGFeRD PDF/A-3 e-invoices checked against EN 16931 and the official French rules (FNFE-MPE FR CTC), with credit notes, deposits, gap-free numbering and validation of received invoices. » ; crates.io `facturx-laravel-rust` 0.5.2 ; relu le 11 déc. 2026 (push 2026-12-09, stars 2, release inchangée) ; entrée proposée par son auteur (#56) |
| https://github.com/hernaninverso/validate-einvoice-action | 301 → 200 | 11 oct. 2026 | Apache-2.0 | oui — push 2026-05-25 ; stars 0 ; release `v1` (2026-05-25) | redirige vers `eleata/validate-einvoice-action` (API `full_name`) ; description API « backed by eleata.io » ; `action.yml` default `api-base` `https://api.eleata.io` |
| https://github.com/invoicenavigator/validate-invoice | 200 | 11 oct. 2026 | MIT | oui — push 2026-03-02 ; stars 0 | **pas de release** (`releases/latest` 404) |
| https://github.com/wsystemdev/einvoice-validate-action | 200 | 28 oct. 2026 | MIT | oui — dépôt créé le 2026-10-26 (`created_at` 2026-10-26T10:50:52Z), push 2026-10-26 ; stars 0 ; release `v1.0.0` (2026-10-26) | description API « validate UBL, CII and ZUGFeRD/Factur-X e-invoices against EN 16931 and XRechnung rules in CI » ; `action.yml` default `api-url` `https://api.wsystem.dev` ; `api-key` « free key: 500 units a month, no card » ; « Without one, each runner IP gets 20 free calls a day. » ; entrée proposée par son éditeur (#26) |
| https://github.com/attestwire/validate-einvoice-action | 200 | 11 oct. 2026 | MIT | oui — push 2026-10-04 ; stars 0 ; release `v1.10.0` (2026-10-04) | description API « Runs locally by default » ; release « v1.10.0: engine 0.14.1 » |
| https://github.com/marketplace/actions/validate-e-invoice-en-16931 | 200 | 11 oct. 2026 | MIT (repo) | oui | fiche Marketplace attestwire |
| https://github.com/marketplace/actions/validate-en16931-e-invoice | 200 | 16 nov. 2026 | EUPL 1.2 (repo ; API `NOASSERTION`) | oui | fiche Marketplace `facturxapi/validate-einvoice` ; latest release affichée `v1.3.0` (`v1.2.0` au 18/10, `v1.1.2` au 11/10) |
| https://github.com/attestwire/en16931 | 200 | 11 oct. 2026 | MIT (API `license.spdx_id`) | oui — push 2026-10-04 ; release `v0.14.1` (`published_at` 2026-10-06) ; stars 1 ; not archived | notes de release « Released 2026-10-04 » |
| https://github.com/ballostark-wq/peppol-xrechnung-ubl-toolkit | 200 | 14 déc. 2026 | MIT (API `license.spdx_id`) | oui — push 2026-12-13 ; release `v2.2.0` (2026-12-13) ; stars 0 ; not archived | description API « Zero-dependency offline CEN EN 16931, Peppol BIS Billing 3.0 & German XRechnung 3.0.2 validator and JSON-to-UBL 2.1 XML compiler (Python 3 & Node.js stdlib). » ; https://invoicespec-edge.pages.dev/ 200 (Pro API « $9/mo » / « $79/yr ») ; legal notice https://invoicespec-edge.pages.dev/legal-notice.html 200 (Seok Hoon Hong, Seoul, South Korea ; « up to 2,500 API calls per month », « rate-limited at 120 requests/minute per key, max 64KB payload » ; opérateur personne physique : nom, ville, pays et e-mail sur la page légale) ; relu le 14 déc. 2026 ; entrée proposée par son opérateur (#64) |
| https://github.com/Zhangxiancheng63/facturcheck-mcp | 200 | 21 déc. 2026 | MIT (API `license.spdx_id`) | oui — dépôt créé le 2026-12-21 ; push 2026-12-21 ; stars 0 ; pas de release (`releases/latest` 404) ; not archived | description API « Deterministic EU EN 16931, XRechnung 3.0, ZUGFeRD 2.3 & Factur-X 1.07 e-invoice validator, XML generator & MCP server (zero runtime LLM calls, XXE-hardened). » ; README : 36 règles déterministes (CII/UBL), arithmétique BigInt en centimes, parseur anti-XXE, serveur MCP stdio (`npx -y github:Zhangxiancheng63/facturcheck-mcp`) ; service hébergé https://lightkittools.site/facturcheck/ 200 « Pro API & Hosted MCP ($29/mo) / Team + PDF/A-3 ($49/mo) » ; /facturcheck/buy.html 200 « One-Time · $14 · No Subscription », « free sandbox up to 32 KB » ; Terms https://lightkittools.site/terms.html 200 « Operator: Xiancheng Zhang (Hangzhou, Zhejiang, China) » ; relu le 22 déc. 2026 ; entrée proposée par son auteur (#73) |
| https://github.com/marketplace?type=actions&query=factur-x | 200 | 11 oct. 2026 | — | — | **« 5 results »** : `validate-en16931-e-invoice`, `validate-e-invoice-en-16931`, `prufix`, `beliq-e-invoice-validate`, `invowerk-api` (avant la release `v1.1.2` le même jour : « 4 results », sans `validate-en16931-e-invoice`) |
| https://github.com/marketplace?type=actions&query=zugferd | 200 | 11 oct. 2026 | — | — | **« 3 results »** : `validate-en16931-e-invoice`, `beliq-e-invoice-validate`, `invowerk-api` (avant la release `v1.1.2` le même jour : « 2 results ») |
| https://github.com/marketplace?type=actions&query=en16931 | 200 | 11 oct. 2026 | — | — | **« 1 result »** : `validate-en16931-e-invoice` |
| https://github.com/awesome-einvoicing/awesome-einvoicing | **404** | 11 oct. 2026 | — | **inexistant** | pas une awesome GitHub |
| https://api.github.com/search/repositories?q=awesome-einvoicing | 200 | 11 oct. 2026 | — | — | `total_count: 1` (`facturxapi/awesome-einvoicing`) |
| https://api.github.com/repos/awesome-einvoicing/awesome-einvoicing | **404** | 11 oct. 2026 | — | inexistant | — |
| https://github.com/sdras/awesome-actions | 200 | 11 oct. 2026 | CC0-1.0 | **stale** — last push **2024-09-01** ; stars **28306** | README : aucune occurrence Factur-X / ZUGFeRD / e-invoice / EN 16931 |
| https://github.com/causa-prima-ai/awesome-invoicing | 200 | 11 oct. 2026 | API `NOASSERTION` | oui — push 2026-07-07 ; stars 1 |  |
| https://github.com/morganrcu/awesome-europe | 200 | 11 oct. 2026 | CC0-1.0 | oui — push 2026-03-24 ; stars 0 |  |
| https://github.com/e-invoice-be/awesome-peppol | 200 | 11 oct. 2026 | **null** | **vide** — README 16 octets `# awesome-peppol` | stars 0 ; push 2026-06-12 |
| https://raw.githubusercontent.com/e-invoice-be/awesome-peppol/main/README.md | 200 | 11 oct. 2026 | null | vide | `# awesome-peppol` |
| https://github.com/itplr-kosit/xrechnung-testsuite | 200 | 11 oct. 2026 | Apache-2.0 | oui — push 2026-09-08 ; stars 99 | release `v2026-08-31` (2026-09-02) ; asset `xrechnung-3.0.2-testsuite-2026-08-31.zip` |
| https://github.com/itplr-kosit/xrechnung-testsuite/releases/tag/v2026-01-31 | 200 | 11 oct. 2026 | Apache-2.0 | oui (n’est plus `releases/latest`) |  |
| https://projekte.kosit.org/xrechnung/xrechnung-testsuite | 200 | 11 oct. 2026 | Apache (page GitLab) | oui | H1 `xrechnung-testsuite` |
| https://raw.githubusercontent.com/itplr-kosit/xrechnung-testsuite/master/LICENSE | 200 | 11 oct. 2026 | Apache-2.0 | — |  |
| https://aktenfein.de/e-rechnung-anzeigen/ | 200 | 13 déc. 2026 | n/a (page) | oui | H1 « E-Rechnung anzeigen », affichage du XML fourni séparément ou intégré au PDF, gratuit. Mentions légales https://aktenfein.de/impressum/ (200), nom et adresse indiqués. Entrée proposée par son opérateur. |
| https://facturxviewer.fr/en | 200 | 19 nov. 2026 | n/a (page ; extension propriétaire) | oui | title « Factur-X Viewer: free e-invoice viewer for ZUGFeRD, Factur-X and XRechnung » ; « 100% local: your invoices never leave your computer » ; « Pro 49 € one-time payment » ; mentions légales https://facturxviewer.fr/mentions-legales (200) : éditeur Nicolas Sage EI (Agence Exert), adresse et SIRET ; entrée proposée par son opérateur (#44) |
| https://github.com/itplr-kosit/xrechnung-visualization | 200 | 7 nov. 2026 | Apache-2.0 | oui — push 2026-10-13 ; stars 134 ; release `v2026-10-13` « XRechnung Visualization 2026-10-13 compatible with XRechnung 3.0 » (2026-10-13) ; asset `xrechnung-3.0.2-visualization-2026-10-13.zip` ; not archived | description API « XSL transformators for web and pdf rendering of German CIUS XRechnung or EN16931-1:2017 [MIRROR OF GitLab] » ; README « Visualizations generated from an XRechnung are NOT valid instances of XRechnung. » ; README « This GitHub repository is only a mirror of our GitLab project repository » |
| https://projekte.kosit.org/xrechnung/xrechnung-visualization | 200 | 7 nov. 2026 | Apache (page GitLab : « Apache License 2.0 ») | oui | H1 `xrechnung-visualization` ; description « Support for web rendering of XRechnung » ; README GitLab (`-/raw/master/README.md`, 200) « Visualizations generated from an XRechnung are NOT valid instances of XRechnung. » |
| https://github.com/kobima6813/einvoice-conformance-matrix | 200 | 20 oct. 2026 | Apache-2.0 (API `license.spdx_id`) | oui — push 2026-10-20 ; stars 0 ; not archived ; 0 release | description API « Reproducible cross-validator conformance matrix for EN 16931 e-invoice generators (KoSIT/XRechnung, CEN, Peppol BIS, due-vs-charged), with a GitHub Action. » ; entrée proposée par son auteur (#19) |
| https://kobima6813.github.io/einvoice-conformance-matrix/check.html | 200 | 26 oct. 2026 | Apache-2.0 (repo) | oui | title « Free e-invoice self-check — E-Invoice Conformance Lab » ; H1 « Check one e-invoice » ; « It is checked locally in your browser and is never uploaded » ; « A subset of EN 16931 business rules » ; « A clean result here does not mean the invoice passes KoSIT, CEN or Peppol validation » ; entrée proposée par son auteur (#24) |
| https://kobima6813.github.io/einvoice-conformance-matrix/pricing.html | 200 | 26 oct. 2026 | n/a | oui | H1 « Pricing » ; One-time check « 290 € » ; Vendor audit « 790 € » |
| https://github.com/facturxapi/validate-einvoice | 200 | 16 nov. 2026 | API `NOASSERTION` | oui — push 2026-11-16T20:52:11Z ; dernier commit `main` 2026-11-16 (`9546c716`) ; stars **4** | description API « GitHub Action that runs the official ConnectingEurope EN 16931 XSLT artefacts (CII/UBL): 1.3.17 by default, 1.3.16 opt-in. » ; `releases/latest` = `v1.3.0` (2026-11-16T20:44:45Z) ; tags `v1` et `v1.3.0` → `8a3d0a25…` (`v1.2.0` → `172c8b82…`, `v1.1.2` → `a805a904…`) |
| https://api.github.com/repos/facturxapi/validate-einvoice | 200 | 16 nov. 2026 | `NOASSERTION` | oui | idem |
| https://api.github.com/repos/facturxapi/validate-einvoice/git/refs/tags/v1 | 200 | 16 nov. 2026 | — | oui | object.sha `8a3d0a25a3047ce664b806b2211d8ddc85c19dfc` (`172c8b82…` au 18/10, `a805a904…` au 11/10, `8457406…` au 18/08) |
| https://github.com/facturxapi/validate-einvoice/actions/runs/32089460503 | 200 | 11 oct. 2026 | — | — | page run publique (non citée dans le README) |
| https://github.com/facturxapi/en16931-oracles | 200 | 16 nov. 2026 | API `EUPL-1.2` | oui — push 2026-11-12T16:52:35Z ; dernier commit `main` 2026-11-12 (`27be10ec`) ; stars **5** ; release `v1.1.0` (2026-08-21) | description API « Reproducible EN 16931 validation oracles — ConnectingEurope 1.3.17 fixtures, SVRL receipts, and mutants. » ; workflow upstream-drift : run planifié 2026-11-16 sur `main` `success` |
| https://api.github.com/repos/facturxapi/en16931-oracles | 200 | 16 nov. 2026 | `EUPL-1.2` | oui | idem |
| https://github.com/facturxapi/en16931-oracles/actions/runs/32081271235 | 200 | 11 oct. 2026 | — | — | page run publique (non citée dans le README) |
| https://validator.invoicerails.io/ | 200 | 12 nov. 2026 | n/a (page) ; operator submission | oui | title « Free E-Invoice Validator - XRechnung, ZUGFeRD, Factur-X, UBL » ; H1 « Validate Your E-Invoice: XRechnung, ZUGFeRD, Factur-X & UBL » ; « automatically deleted after 24 hours » ; https://docs.invoicerails.io/ 200 ; `POST https://api.invoicerails.io/v1/einvoice/validate` HEAD/GET **405** (endpoint POST) ; prix API non affiché (« Contact Sales ») ; legal notice https://legal.finodata.com/finodataservices/en/legal-notice.html 200 (fino data services GmbH, Kassel, HRB 17436) ; entrée proposée par son opérateur (#39) |
| https://docfaro.com/ | 200 | 30 nov. 2026 | n/a (page) ; operator submission ; parser https://github.com/docfaro-com/eu-einvoice-reader MIT (API `license.spdx_id`) ; CLI https://github.com/docfaro-com/einvoice-check 200, MIT (API `license.spdx_id`), created 2026-11-29 | oui | title « Docfaro: open EU e-invoices and signed files without uploading them » ; /xrechnung-validator/ 200, meta description « […] XML schema plus the main EN 16931 and XRechnung rules […] » ; /pro/ 200 « Pro monthly €12 per month » « Pro yearly €99 per year » « Prices include VAT. » « up to 3 files per batch » ; Impressum https://docfaro.com/imprint/ 200 (Chengdu Shanshui Xiangfeng Artificial Intelligence Technology Co., Ltd., Chengdu) ; entrée proposée par son opérateur (#45), CLI ajouté par l'opérateur (#51) |
| https://www.itb.ec.europa.eu/invoice/upload | 200 | 18 oct. 2026 | n/a (Commission) | oui | H1 « eInvoice Validator » ; options `cii`/`ubl`/`credit` « release 1.3.17 » |
| https://www.itb.ec.europa.eu/vitb/rest/invoice/api/validate | HEAD **405** / GET **405** | 11 oct. 2026 | n/a | endpoint POST (HEAD/GET refusés) | attendu pour une API REST ; non un 404 |
| https://e-rechnungsabgleich.pages.dev/ | 200 | 21 déc. 2026 | propriétaire (essai gratuit, licence Firmenversion) ; operator submission | oui — /testfall 200, /testen 200 | H1 « Stimmt der Zahlbetrag im XML? » ; « Es ersetzt keine vollständige XRechnung-Validierung und keine Steuerberatung. » ; « Kostenlos · Bis zu 10 Belege pro Lauf · Ohne Konto oder Upload » ; « bis zu 1.000 Belege eines Ausstellers je Durchlauf » ; « 490 € einmalig Unverbindlicher Richtpreis, ggf. zzgl. gesetzlicher Umsatzsteuer. » ; Impressum https://e-rechnungsabgleich.pages.dev/impressum 200 (Nedim Agic · United DigiArt Vision, Krossensee 2a, 91361 Pinzberg) ; Cloudflare Pages (production), OpenPouch (original URL in #69, HTTP 200) ; entrée proposée par son opérateur (#69) |
| https://einvoicevalidator.eu/en | 200 | 14 oct. 2026 | n/a (service web ; dépôt privé) | oui | title « E-Invoice Validator: check XRechnung & ZUGFeRD free » ; H1 « E-invoice validator. Free, no sign-up. » |
| https://erechio.de/en/ | 200 | 11 nov. 2026 | n/a (page) ; operator submission | oui — rule set KoSIT 2026-08-31 | title « Validate EN 16931 e-invoices in your browser » ; /en/validate/ 200 ; /en/api.html 200 ; /api/ « 119 € inkl. 19 % MwSt. » « Nur für Unternehmer (§ 14 BGB) mit Sitz in Deutschland » ; /en/validate/ meta description « Free EN 16931 validator for UBL and CII invoices and ZUGFeRD/Factur-X PDFs […] » ; Impressum /impressum.html 200 (WS West Solar UG (haftungsbeschränkt), Köln, HRB 117532) ; entrée proposée par son opérateur (#37) |
| https://erechio.de/en/testdata/ | 200 | 22 nov. 2026 | CC0 1.0 (paquet, selon la page) | oui — version 1.0, 2026-11-22 | title « Test data for German e-invoices: XRechnung with payments and errors – free \| eRechio » ; « ZIP, 61 KB · version 1.0, 2026-11-22 · 23 cases, 40 XML files · licence CC0 1.0 · no sign-up » ; ZIP non téléchargé ; /en/api.html remesurée le 23 nov. 2026 (citations mises à jour : « valid one month, no sign-up ») ; ajout à l’entrée eRechio existante, proposé par son opérateur (#47) |
| https://kontevia.de/tools/e-rechnung-pruefen | 200 | 12 oct. 2026 | n/a | oui | title « E-Rechnung prüfen: XRechnung, ZUGFeRD Validator \| Kontevia » ; « Kostenlos, ohne Anmeldung » |
| https://einvoicecheck.com/en/validator | 200 (HEAD et GET) | 18 oct. 2026 | n/a (outil hébergé commercial ; entrée proposée par son mainteneur, #15) | oui | title « XRechnung Validator for reproducible technical checks » ; H1 « Validate an XRechnung against an identified ruleset » ; `/en` 200, FAQ : « Only the XRechnung XML configurations explicitly listed in the interface for UBL 2.1 or CII D16B. This page does not promise ZUGFeRD PDF or end-to-end Peppol validation. » ; `/en/terms` 200 : « The service is free technical validation » ; « free validation phase with no account, no checkout, no payment and no subscription » ; aucun prix dans le HTML |
| https://github.com/e-invoice-be/peppol-cli | 200 | 14 oct. 2026 | MIT (API `license.spdx_id`) | oui ; push 2026-10-14 ; stars 3 ; release `v0.0.7` (2026-10-14) ; not archived | description API « CLI for the e-invoice.be Peppol API » ; `internal/cli/validate.go` : `validate ubl` / `validate json` « against Peppol BIS Billing 3.0 » ; `internal/client/client.go` : POST `/api/validate/ubl` et `/api/validate/json` sur `https://api.e-invoice.be`, clé API requise |
| https://e-invoice.be/peppol-cli | 200 | 14 oct. 2026 | n/a | oui | title « Peppol CLI \| Open-Source E-Invoicing Tool \| e-invoice.be » ; « Requires an e-invoice.be account. » ; « You only pay for the invoices you send or receive, from €0.18. » |
| https://docs.e-invoice.be/cli | 200 | 14 oct. 2026 | n/a | oui | H1 « peppol CLI » ; « The CLI calls the single API host https://api.e-invoice.be » |
| https://github.com/reviewdog/action-eslint | 200 | 11 oct. 2026 | MIT | oui — push 2026-10-08 ; stars 259 | **exclu README** |
| https://github.com/aquasecurity/trivy-action | 200 | 11 oct. 2026 | Apache-2.0 | oui — push 2026-10-07 ; stars 1436 | **exclu README** |
| https://github.com/golangci/golangci-lint-action | 200 | 11 oct. 2026 | MIT | oui — push 2026-10-01 ; stars 1450 | **exclu README** |
| https://github.com/oxsecurity/megalinter | 200 | 11 oct. 2026 | AGPL-3.0 | oui — push 2026-10-11 ; stars 2611 | **exclu README** |
| https://apify.com/rigel/facturx-toolkit | 200 | 21 oct. 2026 | propriétaire (service hébergé, pas de dépôt public) | oui — build `0.1.7` (2026-10-17) | H1 « Factur-X Validator & Generator: ZUGFeRD, EN 16931, FR 2026 » ; « Not an approved platform (PA). » ; « Pay per event, in USD. » ; `document-validated` « $0.015 » ; build `0.1.7` lu via l’API publique Apify (`taggedBuilds.latest`) ; entrée proposée par son auteur (#21) |
| https://valifakt.com/de/xrechnung-validator-online-kostenlos.html | 200 | 1 déc. 2026 | n/a (service) ; CLI and Action MIT (`license.spdx_id` = `MIT`) | oui — validate-einvoice `v1.0.4`, valifakt-cli `v0.1.3` (2026-11-30) ; stars 0 ; Marketplace : aucune carte trouvée | H1 « XRechnung Validator online kostenlos » ; « Valifakt prüft die Datei mit dem offiziellen KoSIT-Validator und der Konfiguration XRechnung 3.0.2. » ; /en/pricing.html 200 « You only pay for conversion. » « 100 conversions per month » « 1,000 conversions per month » « incl. VAT » ; /en/api.html 200 ; Impressum https://valifakt.com/de/impressum.html 200 (Saoud Altamimi, Al Saadiyat Island, Abu Dhabi) ; entrée proposée par son opérateur (#53) |
| https://xrechnung-pro.de/e-rechnung-pruefen | 200 | 8 déc. 2026 | n/a (page) ; operator submission ; Impressum https://xrechnung-pro.de/impressum 200 (Jakob Baumgaertner, c/o-Anschrift Hamburg) | oui | title « E-Rechnung prüfen: XRechnung & ZUGFeRD validieren, kostenlos » ; /preise 200 : « 3 E-Rechnungen pro Monat, ohne Anmeldung », « 10er-Paket 4,90 € einmalig », « 19 € im Jahr » « zzgl. USt. » ; /mcp answers MCP `initialize` (POST) ; relu le 11 déc. 2026 (meta description mise à jour) ; entrée proposée par son opérateur (#60) |
| https://lebak.fr/verifier-facture-electronique/ | 200 | 16 déc. 2026 | n/a (page) ; operator submission ; checker https://github.com/baptistekabel/verificateur-facturx MIT (API `license.spdx_id`), created 2026-12-16, release `v1.0.0` (2026-12-16) | oui | title « Vérifier une facture électronique : Factur-X et mentions » ; meta description « […] Gratuit, sans compte, lu dans votre navigateur. » ; pas de prix sur la page ; mentions légales https://lebak.fr/mentions-legales/ 200 (Lebak SAS, 60 rue François 1er, 75008 Paris, RCS Paris 134 096 767) ; SIREN 134 096 767 lu le 17 déc. 2026 dans recherche-entreprises.api.gouv.fr (LEBAK, nature juridique 5710, créée le 2026-12-15) ; relu le 17 déc. 2026 ; entrée proposée par son opérateur (#68) |
| https://liebreichsoftware.com/tools/de/xrechnung-zugferd-validator/ | 200 | 26 déc. 2026 | n/a (page) ; operator submission ; Action https://github.com/Liebreich-Software/xrechnung-en16931-action MIT (API `license.spdx_id`), créée le 2026-12-25, release `v1.2.1` (2026-12-26) | oui | H1 « XRechnung 3.0 & ZUGFeRD offline im Browser validieren » ; « Bitte prüfen Sie hier die reine XML-Datei (.xml, maximal 2 MB). » ; /tools/de/xrechnung-zugferd-pruefen/ 200, H1 « XRechnung & ZUGFeRD kostenlos live prüfen », « RAM-Prüfung auf deutschem Server · 0 Speicherung · 0 Inhalts-Logging » ; /pricing/ 200 : « €19 one-time final (§ 19 UStG) » « 500 Pro calls (€0.038/call) · Never expires » ; rapport KoSIT €19 « 3 RAM-only runs on German server » ; « €390 one-time final (§ 19 UStG) » « Up to 5 anonymized sample files » ; Impressum https://liebreichsoftware.com/impressum.html 200 (Seyithan Akay, Ochtrup) : « Unser Angebot richtet sich ausschließlich an Unternehmer (B2B). » ; entrée proposée par son opérateur (#80) |
| https://www.pont-facturx.com/ | 200 (HEAD et GET) | 19 déc. 2026 | propriétaire (service commercial) ; operator submission | oui ; mentions légales https://www.pont-facturx.com/legal/mentions (Rayan Sekkat, 8 allée du pré, 72190 Saint-Pavace, France) | H1 « Votre facture en Factur-X, sans changer de logiciel. » ; « Pont-FacturX n'est pas une plateforme agréée » ; « Starter : 9,99 € par mois, 60 factures » ; « Prix TTC » ; mentions légales : « Forme juridique Micro-entrepreneur » ; SIREN 980 099 766 lu le 20 déc. 2026 dans recherche-entreprises.api.gouv.fr (RAYAN SEKKAT, 8 allée du Pré, 72190 Saint-Pavace, nature juridique 1000, créée le 2023-10-02) ; relu le 20 déc. 2026 ; entrée proposée par son opérateur (#70) |
| https://www.pont-facturx.com/valider-facture-facturx | 200 (HEAD et GET) | 19 déc. 2026 | n/a (page) ; operator submission | oui | H1 « Validateur Factur-X en ligne gratuit » ; « PDF Factur-X ou XML CII brut · 4 Mo max » ; « Gratuit · sans compte · fichier analysé en mémoire, jamais conservé » |
| https://erechnungsnavi.de/validator | 200 | 22 déc. 2026 | n/a (page) ; operator submission | oui — KoSIT xrechnung-3.0.2 (31.08.2026) | title « XRechnung & ZUGFeRD prüfen: kostenlos online, ohne Upload » ; « Kostenlos, ohne Anmeldung. » ; « verbindlich ist die Prüfung mit dem offiziellen KoSIT-Validator » ; /pruefregel-atlas 200, H1 « Prüfregel-Atlas: 305 Prüfregeln der XRechnung » ; Impressum https://erechnungsnavi.de/impressum 200 (David Woodward, Dillenburger Straße 89, 57074 Siegen) ; « Stand 21.12.2026 sind 382 von 408 Testdateien identisch » (comparaison avec le validateur KoSIT 1.6.3, déclarée par l'opérateur) ; pas de prix sur la page ; relu le 22 déc. 2026 ; entrée proposée par son opérateur (#77) |

| https://facturnorm.com/en/validate | 200 | 7 déc. 2026 | n/a (service web) | oui | H1 « Free Official-Grade E-Invoice Validator » ; « Inspect ZUGFeRD 2.5, XRechnung 3.0, and Factur-X 1.09 files against XSD, Schematron (EN 16931 / BR-DE / BR-FR), and veraPDF PDF/A-3b » ; /en/pricing 200 (Starter Pack €19 / 15 exports, Flex Pack €49 / 60 exports, Pro €149/year, Team/API Early Access ; relu le 11 déc. 2026 : « 0% Reverse Charge with a valid EU VAT ID, or automatic VAT checkout for small businesses without a VAT ID. ») ; Legal Notice https://facturnorm.com/en/legal/notice 200 (SINOEV LTD, 71-75 Shelton Street, Covent Garden, London, WC2H 9JQ, United Kingdom) ; entrée proposée par son opérateur (#58) |
---

## HTTP ≠ 200 (ce run)

| URL | HTTP | Note |
|---|---|---|
| https://github.com/awesome-einvoicing/awesome-einvoicing | 404 | liste absente |
| https://api.github.com/repos/awesome-einvoicing/awesome-einvoicing | 404 | idem |
| https://facturevalide.fr/tarifs | 404 | pas une fiche README |
| https://facturevalide.fr/tarifs.html | 404 | idem |
| https://raw.githubusercontent.com/akretion/factur-x/master/LICENSE | 404 | vrai chemin `LICENSE.txt` |
| https://raw.githubusercontent.com/stephanstapel/ZUGFeRD-csharp/master/LICENSE | 404 | vrai chemin `LICENSE.txt` |
| https://e-rechnung-api.fly.dev/ | HEAD 405 / GET 200 | exception de méthode ; GET utilisé pour la citation |
| https://e-rechnung-api.fly.dev/validator | HEAD 405 / GET 200 | idem |
| https://invoicein-api.peculiar.systems/docs | HEAD 405 / GET 200 | idem |
| https://www.itb.ec.europa.eu/vitb/rest/invoice/api/validate | HEAD 405 / GET 405 | POST-only |
| https://api.eleata.io | GET 502 (2 essais) | racine seulement ; valeur par défaut `api-base` de `eleata/validate-einvoice-action`, pas un lien README ; endpoints de l’API non appelés |

---

## Deltas vs 11 oct. 2026

Relevé partiel du 18 oct. 2026, limité à la publication EN16931 1.3.17 et à l'entrée E-Invoice Check (#15).

| Entrée | 11/10 | 18/10 |
|---|---|---|
| ConnectingEurope/eInvoicing-EN16931 | branche `validation-1.3.17` fusionnée, sans tag ni release ; stars 259 | release **`validation-1.3.17`** (2026-10-12T12:28:45Z), `releases/latest` ; stars 261 |
| Registre EC EN16931 | dernière version 1.3.16 (16/04/26) | **1.3.17**, « Published: 12/10/26 », date d'effet 15/11/26 |
| ITB eInvoice Validator | « release 1.3.16 » | « release 1.3.17 » |
| ConnectingEurope examples (Corpora) | release `validation-1.3.16` | release **`validation-1.3.17`** |
| facturxapi/validate-einvoice | description « … 1.3.16 XSLT … » ; release `v1.1.2` ; `v1` → `a805a904` | description « … 1.3.16 by default, 1.3.17 opt-in » ; release **`v1.2.0`** ; `v1` → `172c8b82` |
| facturxapi/en16931-oracles | description « … 1.3.16 fixtures … » | description « … 1.3.17 fixtures … » ; release inchangée `v1.1.0` |
| E-Invoice Check (Validators) | absent | ajouté (#15, proposé par son mainteneur) ; remesuré 2026-10-18T21:34:11Z : title, H1, FAQ `/en` et Terms cités, prix `[non-mesure]` |

## Deltas vs 18 août 2026

| Entrée | 18/08 | 11/10 |
|---|---|---|
| fnfempe/France_RFE | `v1.4.0.03` (2026-08-04) | **`v1.4.0.04`** (`published_at` 2026-09-04T22:42:01Z) ; aucun asset déposé |
| DGFiP plateformes | modifié le 17/08/2026 | **modifié le 22/09/2026** |
| FNFE-MPE Ressources | schematrons BR-FR-CTC fix03 du 4 août | **fix04 du 4 septembre** (`…V1.4.0.04.zip`) |
| ConnectingEurope/eInvoicing-EN16931 | push 2026-04-14 ; stars 252 | push **2026-10-11** (fusion branche `validation-1.3.17`, sans tag ni release) ; stars 259 |
| Registre EC EN16931 | 1.3.16 | 1.3.16 (publication automne annoncée « next 09 Oct 2026 », rien de listé au 11/10) |
| FacturX API | prix `[non-mesure]` | **retiré** (produit commercial du mainteneur de la liste) |
| FormatX title | « FormatX - Convertir PDF en Factur-X gratuitement » | « … \| Facture électronique conforme » |
| FormatX `/api-docs` | Free 10 / Pro 100 / Business 500 factures/mois | « Aucun quota mensuel, aucune facturation. » ; 60 requêtes/minute |
| Get FacturX home | H1 « La boîte à outils Factur-X qui complète votre Plateforme Agréée » ; CTA 4 utilisations / jour ; HEAD 405 | H1 « Créez, envoyez et recevez vos factures Factur-X, sans ERP » ; CTA **absent** ; HEAD **200** |
| Get FacturX `/validate` title | « Validateur Factur-X en ligne gratuit » | « Factur-X Validator : validateur Factur-X gratuit en ligne » |
| Mustangproject site | 2.25.0 (05.08.2026) ; `Mustang-CLI-2.25.0.jar` | **2.26.0** (25.08.2026) ; `Mustang-CLI-2.26.0.jar` |
| Marketplace `factur-x` | « 1 result » | « 5 results » (facturxapi après `v1.1.2`, attestwire, prufix, beliq, invowerk) |
| Marketplace `zugferd` | « 0 results » | « 3 results » (facturxapi après `v1.1.2`, beliq, invowerk) |
| Marketplace `en16931` | non relevé dans ce fichier | « 1 result » (`facturxapi/validate-einvoice`) |
| attestwire/validate-einvoice-action | tag `v1.0.0` | release **`v1.10.0`** (2026-10-04) |
| facturxapi/validate-einvoice | stars 0 ; tag `v1` = `8457406…` | stars **4** ; description changée ; `releases/latest` `v1.1.2` ; tags `v1`, `v1.1.2` = `a805a904…` |
| hernaninverso/validate-einvoice-action | dépôt à ce nom | **redirige vers `eleata/validate-einvoice-action`** ; description API changée |
| akretion/factur-x | stars 303 ; `6.7` (2026-08-08) | stars **310** ; release **`7.5`** (2026-10-09) |
| attestwire/en16931 | push 2026-08-18 ; tag `v0.7.3` (relevé 17 sept.) | push 2026-10-04 ; release **`v0.14.1`** |
| horstoeko/zugferd | stars 432 ; push 2026-08-04 ; `v1.0.124` | stars **437** ; push 2026-10-02 ; **`v1.0.132`** (2026-08-30) ; README names `horstoeko/invoicesuite` as successor |
| pretix/python-drafthorse | stars 176 | stars **179** ; description API « Pure-python ZUGFeRD implementation » |
| stephanstapel/ZUGFeRD-csharp | stars 392 ; push 2026-08-05 ; `18.0.0` | stars **395** ; push 2026-10-09 ; **`18.0.1`** ; README announces end of maintenance on November 30, 2026, names FactoorSharp as successor |
| ZUGFeRD/mustangproject | stars 451 ; push 2026-08-17 ; `core-2.25.0` | stars **480** ; push 2026-10-10 ; **`core-2.26.0`** (2026-08-25) |
| itplr-kosit/xrechnung-testsuite | push 2026-08-14 ; `v2026-01-31` ; stars 96 | push 2026-09-08 ; **`v2026-08-31`** (2026-09-02) ; stars 99 |
| facturxapi/en16931-oracles | stars 0 | stars **4** ; description changée ; release `v1.1.0` (2026-08-21) |
| sdras/awesome-actions | stars 28140 | stars **28306** |
| E-Rechnung API (`/`, `/validator`) | ajouté le 10 oct. 2026 (HTTP 200) | HEAD **405** / GET 200 |
| entreprendre.service-public.fr/actualites/A15683 | HEAD 200 | 301 → `entreprendre.service-public.gouv.fr` (200) |
| exclus README (eslint / trivy / golangci / megalinter) | stars 260 / 1396 / 1444 / 2558 | stars 259 / 1436 / 1450 / 2611 |

Aucun dépôt de la liste principale n’est `archived`.

---

## Deltas vs 16 août 2026

| Entrée | 16/08 | 18/08 |
|---|---|---|
| Get FacturX CTA | 2 utilisations / jour | **4 utilisations / jour** |
| Get FacturX home HEAD | 200 | **405** (GET 200) |
| DGFiP plateformes | modifié le 12/08/2026 | **modifié le 17/08/2026** |
| ZUGFeRD/mustangproject | stars 450 ; push 2026-08-11 | stars **451** ; push **2026-08-17** |
| sdras/awesome-actions | stars 28130 | stars **28140** |
| oxsecurity/megalinter | stars 2557 | stars **2558** (exclu README) |
| facturxapi/validate-einvoice | absent CHECKS | public ; stars 0 ; tag `v1` = `8457406…` |
| facturxapi/en16931-oracles | absent CHECKS | public ; stars 0 |
| ITB upload | absent CHECKS | GET 200 ; release 1.3.16 affichée |

Aucun dépôt de la liste principale n’est `archived`.

---

## « Vit encore ? » — alertes

| Entrée | Alerte |
|---|---|
| `awesome-einvoicing/awesome-einvoicing` | 404 |
| `e-invoice-be/awesome-peppol` | README d’une ligne |
| `sdras/awesome-actions` | last push 2024-09-01 (> 18 mois) |
| `invoicenavigator/validate-invoice` | 0 stars, 0 release |
| `eleata` (ex-`hernaninverso`) / `attestwire/validate-einvoice-action` | 0 stars |
| `stephanstapel/ZUGFeRD-csharp` | README : « My maintenance of this project will end on November 30, 2026. » |
| `horstoeko/zugferd` | README names `horstoeko/invoicesuite` as « The official successor » |
| Pack FNFE | ZIP derrière e-mail |
| Pack FeRD | ZIP non mesuré |

---

## Licences (synthèse API / fichier)

| SPDX / constat | Entrées |
|---|---|
| EUPL 1.2 (fichier ; API NOASSERTION) | ConnectingEurope/eInvoicing-EN16931 ; facturxapi/validate-einvoice (NOTICE) |
| Apache-2.0 | France_RFE, mustangproject, NaluKit/paniolo, phax/phive, phax/phorm, phax/kaltblut, phax/en16931-cii2ubl, phax/en16931-purifier, phax/en16931-ubl2cii, phax/ph-cii, phax/ph-redact, phax/ph-ubl, phax/phlox, phax/zugferd-to-peppol-bis, python-drafthorse, ZUGFeRD-csharp, xrechnung-testsuite, xrechnung-visualization, eleata (ex-hernaninverso), trivy-action |
| MIT | Antoine-Collard/facturx-laravel-rust, horstoeko/zugferd, invoicenavigator, wsystemdev/einvoice-validate-action, attestwire (Action + en16931), reviewdog/action-eslint, golangci-lint-action |
| CC0-1.0 | sdras/awesome-actions, morganrcu/awesome-europe ; **texte de cette liste** |
| CC0 1.0 (fichier ; API NOASSERTION) | causa-prima-ai/awesome-invoicing |
| BSD 3-clause (fichier ; API NOASSERTION) | akretion/factur-x |
| API `NOASSERTION` ; README Apache 2 (code Java) | phax/phive-rules |
| AGPL-3.0 | oxsecurity/megalinter (exclu README) |
| `licence: null` | e-invoice-be/awesome-peppol |
| n/a | sites validateurs, FNFE gate, FeRD Infopaket, boutique AFNOR, pages .gouv, ITB |

---

*Fin des checks 11 oct. 2026.*
