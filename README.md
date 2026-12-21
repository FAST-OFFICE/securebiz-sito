# securebiz-sito

Archivio storico SecureBiz 2024. Sito HTML5 responsive senza build o dipendenze JavaScript. Tutti i file web risiedono in `public/`; il contenuto è pubblicato automaticamente nella root di www.securebiz.it da GitHub Pages tramite `.github/workflows/pages.yml`.

- Conservati immagini, quattro video desktop, due PDF originali e contenuti del programma.
- Eliminati Adobe Edge Animate, jQuery, redirect user-agent, banner non funzionante e mappe incorporate. Le vecchie pagine /mob/ rinviano alle pagine responsive.
- Le iscrizioni 2024 sono storiche. Informativa evento conservata come documento storico; verificare separatamente gli obblighi privacy del sito e del provider.
- Canonical e sitemap assumono https://www.securebiz.it/; verificare DNS, HTTPS e redirect host prima della pubblicazione.
- I file font originali non sono redistribuiti; utilizzato font di sistema. Archivio ZIP originale da conservare separatamente.
- Test locale: `python -m http.server 8000 --bind 127.0.0.1 --directory public` dalla radice del repository.
