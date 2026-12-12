# Sito Ivan Liuzzo — guida

Sito statico su **GitHub Pages**, costruito con **Jekyll**. GitHub lo compila da solo a ogni modifica: non serve installare nulla sul computer.

## Struttura

```
_config.yml          impostazioni (titolo, username Buttondown, dominio)
_layouts/            modelli HTML: default (cornice), work (scheda lavoro), text (testo)
_works/              un file .md per ogni lavoro  → /work/nome-file/
_posts/              un file .md per ogni testo  → /texts/anno/mese/giorno/titolo/
_drafts/             bozze e modello di testo (non pubblicate)
_data/agenda.yml     agenda: upcoming e selected past
index.html           homepage (riga "Now")
work/ field/ texts/ agenda/ contact/   pagine di sezione
assets/css/style.css tutto il design
feed.xml             feed RSS dei testi (serve anche per la newsletter)
files/               PDF CV/Bio, foto stampa
```

## 1. Mettere il sito online

1. Su github.com crea un repository pubblico. Se lo chiami `NOMEUTENTE.github.io`, il sito sarà su `https://NOMEUTENTE.github.io`.
2. **Add file → Upload files**: trascina *il contenuto* della cartella `site` (non la cartella stessa) → **Commit changes**.
3. **Settings → Pages** → Source: *Deploy from a branch* → branch `main`, cartella `/ (root)` → Save.
4. Dopo 1–2 minuti il sito è online.

## 2. Pubblicare un testo (ogni domenica)

1. Nel repository apri la cartella `_posts` → **Add file → Create new file**.
2. Nome del file: `AAAA-MM-GG-titolo-breve.md`, per esempio `2026-12-19-bungaya.md`. La data nel nome è la data di pubblicazione.
3. Incolla in cima:

```
---
title: Il titolo
number: 1
place: Bungaya, Bali
---

Il testo. Paragrafi separati da una riga vuota.
```

4. **Commit changes**. In un paio di minuti il testo è online, nella lista Texts e nel feed RSS.

Formato settimanale: 1 registrazione + 1–3 foto + 100–200 parole. Campi facoltativi nell'intestazione:

```
number: 1
place: Bungaya, Bali
soundcloud: https://soundcloud.com/utente/traccia
photos:
  - { src: /files/2026-12-13-foto1.jpg, caption: Didascalia }
```

Le foto vanno caricate prima in `files/`. Un modello completo è in `_drafts/titolo-del-testo.md`. Corsivo `*così*`, grassetto `**così**`, link `[testo](https://...)`, citazione con `>` a inizio riga. Per un'immagine: caricala in `files/` e scrivi `![descrizione](/files/nome.jpg)`.

## 3. Aggiungere o completare un lavoro

Crea o modifica un file in `_works/`. Tutti i campi sono facoltativi tranne `title`:

```
---
title: Titolo
year: 2026
order: 15            # posizione nella lista (numero più basso = più in alto)
subtitle: for ensemble
authors: Ivan Liuzzo – Altro Nome
youtube: ID_DEL_VIDEO        # la parte dopo watch?v=
performers:
  - { name: Nome, role: strumento }
details:
  - { label: Duration, value: "20 min" }
performances:
  - "Luogo — data"
credits:
  - { label: Recording, value: "Nome" }
links:
  - { label: Audio — Bandcamp, url: "https://..." }
---

Testo del lavoro (note di programma). Se manca, la pagina mostra "Text to follow."
```

Un sotto-lavoro (come Irei dentro Irei / Tikur) ha in più `parent: irei-tikur` e `parent_title: Irei / Tikur`.

## 4. Agenda, riga "Now", contatti

- Agenda: modifica `_data/agenda.yml`.
- Riga "Now": in `index.html`, la riga che inizia con `<p class="home__now">`.
- Contatti: `contact/index.html` (link Instagram, SoundCloud).
- CV: `_data/cv.yml`.
- Audio SoundCloud in un lavoro: aggiungi `soundcloud: https://soundcloud.com/...` nell'intestazione.

## 5. Newsletter (Buttondown)

1. Crea un account su buttondown.com.
2. In `_config.yml` sostituisci `USERNAME` con il tuo username Buttondown. I moduli di iscrizione del sito funzionano da subito.
3. Ogni settimana, dopo aver pubblicato il testo, lo invii da Buttondown agli iscritti (copia-incolla, oppure collegando il feed `/feed.xml` se il tuo piano Buttondown lo prevede).

## 6. Dominio

1. Compra il dominio (es. Infomaniak per un .ch, oppure Cloudflare / Namecheap).
2. Nel repository: **Settings → Pages → Custom domain**, scrivi il dominio → Save (GitHub crea il file `CNAME`).
3. Dal registrar, nei DNS:
   - 4 record **A** per il dominio principale: `185.199.108.153`, `185.199.109.153`, `185.199.110.153`, `185.199.111.153`
   - 1 record **CNAME** per `www` → `NOMEUTENTE.github.io`
4. Quando GitHub lo permette, attiva **Enforce HTTPS**.
5. In `_config.yml` scrivi l'indirizzo completo in `url:` (serve per il feed RSS).

## Per la designer

- Tutto il design è in `assets/css/style.css`. Le variabili in `:root` (font, colori, misure, larghezza di lettura `--text-max`) sono il punto di partenza. Il dark mode è in `@media (prefers-color-scheme: dark)`.
- L'HTML è in `_layouts/` (cornice, scheda lavoro, testo) e nelle pagine di sezione. Le classi sono descrittive (`work-item`, `text__body`, `newsletter`…).
- Per un webfont: aggiungilo in `_layouts/default.html` dentro `<head>` e cambia `--font-body`.
- Per lavorare insieme: **Settings → Collaborators → Add people** nel repository. Lei modifica il CSS, tu i contenuti, sullo stesso repository.
