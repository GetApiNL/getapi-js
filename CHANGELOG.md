# Wijzigingen

Dit project volgt [Semantic Versioning](https://semver.org/lang/nl/).

## Nog niet uitgebracht

- **API-spec bijgewerkt naar de stand van 1 januari 2027** ([openapi.json](https://getapi.nl/openapi.json), 37 paden). Nieuw ten opzichte van de vorige spec: `/v1/isde/meldcodes`, `/v1/isde/meldcodes/{meldcode}`, `/v1/property/energy-label/postcode/{zipcode}`, `/v1/ping` en de parameter `live` op `/v1/property/energy-label`.
- Nieuw: `isde.search` en `isde.get` voor ISDE-meldcodes en subsidiebedragen van RVO.
- Nieuw: `property.energyLabelsByPostcode` voor aantallen energielabels per postcodegebied of postcode.
- Nieuw: `property.energyLabel({ ..., live: true })` vraagt het label rechtstreeks op bij EP-Online. Het antwoord bevat nu `_meta` met `cached` en `disruption`.
- Nieuw: `ping` controleert gratis of de API bereikbaar is en je key werkt.
- `property.energyLabel` wacht standaard 35 seconden in plaats van 15, omdat de API zelf tot 30 seconden op EP-Online kan wachten. Een eigen `timeoutMs` blijft gelden.

## 1.0.1

- Een eigen `signal` bij een aanroep werkt nu ook op Node 18 en 19 (`AbortSignal.any` is niet meer nodig).
- Pakketvalidatie, code-stijl (Prettier), linting (ESLint) en tests op Node 18 tot en met 24 zijn onderdeel van de release.

## 1.0.0

- Eerste versie: KVK, adressen (BAG), pandgegevens (WOZ, energielabel), controles (BTW, IBAN, e-mail, DNSBL), opzoeken (IP, DNS), RDW, CBS SBI, DSO en NDW.
- Zonder runtime-afhankelijkheden, met ESM, CommonJS en TypeScript-types.
