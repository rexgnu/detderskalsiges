# Det der skal siges — Kajsa Li Paludan

Hjemmeside for Kajsa Li Paludan, skribent og foredragsholder.

- **Live:** https://kajsapaludan.se (GitHub Pages svarer også på https://kajsali87.github.io/detderskalsiges/)
- **Kilde:** [`index.html`](index.html) — én selvstændig fil. Alle billeder og skrifttyper er indlejret som data-URI'er, så siden virker overalt uden eksterne afhængigheder.
- **Billedkilder:** [`assets/`](assets/) — de behandlede (sort/hvide, beskårne) billeder, der bruges på siden. Nyttige, hvis noget skal genbeskæres.

## Sådan opdaterer du siden

1. Ret i `index.html`.
2. Kør:

   ```bash
   git add -A && git commit -m "kort beskrivelse" && git push
   ```

3. GitHub Pages bygger og opdaterer siden automatisk (~1 minut). Hård-genindlæs, hvis browseren viser den gamle version.

## Design

- **Titel:** Oswald (kondenseret) med det kursiverede "siges" i Palatino-serif.
- **Brødtekst:** Palatino. **Labels/menu:** system-sans.
- **Palet:** bone-papir `#F2F1EB`, blæk `#1B1A1E`, oxblood-accent `#7C2B2F`. Fuldt mørkt tema.
- **Skrifter** (Oswald + Bodoni Moda) er indbygget i filen som `@font-face` data-URI'er.

### Regler
- **Ingen em-dashes** (—). Brug dansk tankestreg (–).
- Maks. to linjer ad gangen i de "skarpe" afsnit; del gerne sætninger.
- Behold det rolige, redaktionelle udtryk — fiks teksttyngde med struktur (folde-ud, kort, luft), ikke ved at forsimple designet.

## Sektioner

Hero → Tre indgange → Citat → Essays → Foredrag → Om → Bøger → Samarbejde → Book → Støt → Nyhedsbrev → Footer.

## Eget domæne (kajsapaludan.se)

Filen [`CNAME`](CNAME) i repoets rod fortæller GitHub Pages, at siden skal svare på
`kajsapaludan.se`. Domænet ligger hos Cloudflare (navneservere `nena`/`rocco.ns.cloudflare.com`).

**DNS hos Cloudflare – disse records skal stå der:**

| Type  | Navn | Værdi                  | Proxy |
|-------|------|------------------------|-------|
| A     | `@`  | `185.199.108.153`      | DNS only (grå sky) |
| A     | `@`  | `185.199.109.153`      | DNS only |
| A     | `@`  | `185.199.110.153`      | DNS only |
| A     | `@`  | `185.199.111.153`      | DNS only |
| AAAA  | `@`  | `2606:50c0:8000::153`  | DNS only |
| AAAA  | `@`  | `2606:50c0:8001::153`  | DNS only |
| AAAA  | `@`  | `2606:50c0:8002::153`  | DNS only |
| AAAA  | `@`  | `2606:50c0:8003::153`  | DNS only |
| CNAME | `www`| `kajsali87.github.io.` | DNS only |

Vigtigt: proxy skal være slået **fra** (grå sky). Med orange sky kan GitHub ikke
udstede sit HTTPS-certifikat, og siden ender i en redirect-løkke.

Rør ikke ved eksisterende MX- eller TXT-records – mail afhænger af dem.

På GitHub: **Settings → Pages → Custom domain** = `kajsapaludan.se`, og
**Enforce HTTPS** slået til, når certifikatet er udstedt (kan tage op til et døgn).
GitHub sender selv `www` videre til apex.

## Endnu ikke på plads

- Booking-mail: `kontakt@kajsapaludan.dk` – `.dk`-domænet har ingen DNS i dag, så den adresse virker næppe. Skal formentlig være `kontakt@kajsapaludan.se` med MX-records hos Cloudflare.
- MobilePay: svensk nummer indtil videre (skift til dansk for at undgå gebyr).
- Betalt Substack-abonnement er ikke slået til endnu ("Bliv støttemedlem").
- Facebook linker til profilen; X mangler et link.
