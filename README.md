# Lichtsystemen — Leerportaal & Solid Bind

- **Leerportaal (Repository):** https://github.com/goija/lichtsystemen
- **Live Portaal:** https://lichtsystemen.vercel.app/
- **Leerbladen & Solid Bind:** https://lichtsystemen.vercel.app/bind.html

---

## Wat is Solid Bind?

**Solid Bind** (`bind.html`) is een 100% offline-first, standalone portaal dat alle leerbladen, simulatoren en mediabestanden in deze repository koppelt volgens de **W3C Solid / Linked Data Platform (LDP)**-standaard — zonder `<iframe>`, zonder externe CDN's en zonder cloud-lock-in.

In plaats van losse webpagina's vormt de repository één samenhangende **LDP-container** met:

- **`solid-binding.ttl`** — RDF/Turtle-manifest dat alle bestanden en relaties machineleesbaar vastlegt (verankerd op `@base <https://lichtsystemen.vercel.app/>`).
- **`solid-binding.ttl.acl`** — Web Access Control (WAC)-beleid voor lees-, schrijf- en beheerrechten (`acl:Read`, `acl:Write`, `acl:Control`).
- **`manifest.json`** — Automatisch gegenereerde bestandsindex die door `bind.html` wordt ingelezen.
- **`BroadcastChannel` & `localStorage`** — Lokale synchronisatie (o.a. videotijdcode) tussen open tabbladen, plus optionele **N3 PATCH** (`text/n3`) naar een eigen Solid Pod.

---

## Gekoppelde Resources

| Bestand / Resource | Type | Omschrijving |
| --- | --- | --- |
| `index.html` | HTML5 | Startportaal & Solid Pod-overzicht |
| `bind.html` | HTML5 | Dynamische Solid Bind-interface met live `.ttl`/`.acl`-export |
| `totaalcockpit_v17_lichtsystemen_vortex_xerte_pro_solid_lws_suite(1).html` | HTML5 | Totaalcockpit v17 — Lichtsystemen, VORTEX, Xerte Pro & Solid/LWS |
| `leerblad.html` | HTML5 | Uitgebreid Leerblad — Earth–Man–Heaven-kubus, 6D-hyperkubus ($Q_6$), Corvus & *The Raven* |
| `De_Architectuur_van_het_Zichtbare_—_Observatorium_voor_Ste(1).html` | HTML5 | Observatorium voor Sterrenkunde, Waarneming & Modelvorming |
| `Kleurenkaart_en_Lichtechtheidsoverzicht.html` | HTML5 | Redundantie & Codeersystemen — IALA, 8-Ankerpalet, OKLCH, Autostereogram & IPv6 |
| `How_Your_Brain_Actively_Edits_Reality.mp4` | MP4 | Gekoppelde video-resource met lokale tijdcode-synchronisatie |
| [Uitgebreid Leerblad: C2PA Content Credentials](https://goija.substack.com/p/uitgebreid-leerblad-c2pa-content) | Extern (`rdfs:seeAlso`) | Substack-publicatie over C2PA Hard/Soft Binding |

---

## Automatische updates bij nieuwe uploads

Zodra je een nieuw bestand uploadt naar de `main`-branch van `goija/lichtsystemen`:

1. De GitHub Action (`.github/workflows/update-binding.yml`) scant de hoofdmap automatisch.
2. `manifest.json`, `solid-binding.ttl` en `solid-binding.ttl.acl` worden direct bijgewerkt met geldige RFC 3987-encoding.
3. Vercel publiceert de update automatisch op https://lichtsystemen.vercel.app/bind.html.
4. Zonder actie-run kun je in `bind.html` ook handmatig op **Scan GitHub-map (live)** klikken om nieuwe bestanden direct zichtbaar te maken.

---

## Architectuur & Toegankelijkheid

- **Offline-First & Zero-Trust:** werkt volledig lokaal in de browser, zonder externe trackers of externe scripts.
- **Veilige DOM-opbouw:** geen `<iframe>`, geen `eval()` en geen `innerHTML`.
- **WCAG 2.2 AAA:** hoog contrast op FC 103 Ivoor (`#FFF4D8`) met Zeeuws meekraprood (`#A31C1C`), schaalbare typografie (`16px` / `18px` / `20px`) en volledige toetsenbordnavigatie.

---

## Licentie & Gebruiksvoorwaarden

**Alleen voor particulier en persoonlijk gebruik.**  
Bedrijven en overheid hebben geen toestemming tot gebruik, reproductie of verspreiding van deze code, analyses of lay-out.
