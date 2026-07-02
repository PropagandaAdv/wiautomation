# WiAutomation — Homepage Redesign

Redesign della homepage [it.wiautomation.com](https://it.wiautomation.com/) in chiave premium/istituzionale,
ispirato all'estetica di Audi e Tesla. Sito statico, nessuna build richiesta.

## Struttura

```
index.html            homepage completa (10 sezioni)
area-riservata.html   pagina stub — accesso account cliente
prenotazioni.html     pagina stub — prenotazione assistenza/consulenza
main.js                interazioni: header sticky, menu mobile, reveal on scroll
```

Tailwind CSS è caricato via CDN (`cdn.tailwindcss.com`) direttamente nell'`<head>` di ogni pagina:
nessun passaggio di build, nessuna dipendenza npm.

## Design tokens

| Token | Valore | Uso |
|---|---|---|
| `ink` | `#0A0E14` | Sfondo primario (dark) |
| `navy` | `#0F1721` | Sfondo secondario / header mobile |
| `teal` | `#00E5C7` | Accento brand, CTA, hover |
| `mist` | `#F5F7FA` | Testo su sfondo scuro |
| `fog` | `#F2F4F7` | Sfondo sezioni chiare |
| `greydark` | `#5B6472` | Testo secondario su sfondo chiaro |

Tipografia: **Space Grotesk** (titoli) + **Inter** (corpo testo), caricati da Google Fonts.
Griglia spaziature: multipli di 8px (Tailwind default).

## Immagini generate

Le immagini hero e delle sezioni sono generate su misura e ospitate su un link temporaneo
(valido alcuni mesi). **Prima della messa online definitiva**, scarica queste immagini e
sostituiscile con asset ospitati in modo permanente (es. cartella `/public` del repo, o CDN):

- Hero — braccio robotico industriale, illuminazione teal
- Assistenza — dettaglio pannello di controllo
- Prenotazioni — interfaccia calendario astratta
- Istituzionale — facility logistica

## Come caricare su GitHub (manuale)

1. Crea un nuovo repository su [github.com/new](https://github.com/new) (es. `wiautomation-homepage`).
2. Trascina tutti i file di questa cartella (incluso questo `README.md`) nella pagina
   "Add file → Upload files" del repository, oppure clona il repo vuoto e copia i file dentro
   con il tuo client Git/Finder abituale.
3. Commit su `main`.

## Come pubblicare su Vercel

Nessuna build richiesta: quando importi il repository su [vercel.com/new](https://vercel.com/new),
lascia "Framework Preset" su **Other** — Vercel servirà i file HTML/JS così come sono.
In alternativa, trascina direttamente la cartella nella pagina di import di Vercel per un deploy istantaneo.

## Contenuti ancora da collegare

- `area-riservata.html` e `prenotazioni.html` sono stub visivi: form e login non sono funzionanti
  (nessun backend). Da collegare al sistema di autenticazione/prenotazione reale quando disponibile.
- I settori "serviti" in home sono generici (Automotive & Testing, Packaging, Impiantistica,
  Elettrotecnica, Navale, Manifatturiero): non sono stati pubblicati i nomi dei clienti storici
  forniti in fase di brief, per non esporre loghi/ragioni sociali senza autorizzazione esplicita.
