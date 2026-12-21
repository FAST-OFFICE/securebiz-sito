# securebiz-sito

Sito SecureBiz Security Solutions e archivio storico del convegno SecureBiz 2024. GitHub Pages pubblica esclusivamente `public/` tramite `.github/workflows/pages.yml`.

- La homepage presenta i servizi di implementazione, monitoraggio e supporto. Il nuovo marchio vettoriale è in `public/assets/securebiz.svg`. La palette è coordinata alla [divisione Cybersecurity di FastOffice](https://github.com/FAST-OFFICE/fastoffice-sito/blob/main/BRAND-GUIDELINES.md): blu `#365B7B`, tinta chiara `#E4EDF3`, grafite `#353A3E`. Mantenere allineati SVG, PNG di anteprima, favicon e la copia del logo nel sito Polinomio; non modificare l'identità storica del convegno.
- Tutte le pagine e risorse del convegno sono conservate sotto `public/2024/`; il logo storico e il CSS non sono più utilizzati dalla home servizi.
- Le vecchie pagine e le pagine mobili sono redirect HTML con canonical e meta refresh istantaneo, più JavaScript per conservare query e frammento. GitHub Pages non consente codici HTTP 301/302 personalizzati.
- I vecchi URL diretti dei PDF e dei quattro video sono conservati come copie identiche per compatibilità.
- Solo sulla homepage il JavaScript rinvia a /2024/ i visitatori provenienti da confassociazioni.eu, onif.it, andrealazzarotto.com, massimochirivi.net, linkedin.com e lnkd.in (host e sottodomini). Se il browser non trasmette il referrer, resta sulla homepage commerciale. LinkedIn non sempre trasmette il percorso del singolo post; la regola per dominio copre il post storico ma anche altri accessi da LinkedIn. Per un link commerciale esplicito usare https://www.securebiz.it/?servizi=1. Non vengono memorizzati cookie, referrer o dati per questa regola.
- Non sono stati aggiunti moduli o strumenti di tracciamento alla nuova home. La vecchia informativa privacy appartiene al convegno; verificare separatamente l'informativa del sito commerciale.
- Test locale: `python -m http.server 8000 --bind 127.0.0.1 --directory public`.
