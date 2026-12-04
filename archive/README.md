# Archivio iscrizioni 2026

`index-2026-iscrizioni.html` è la pagina completa com'era mentre le candidature
erano aperte, salvata il 4 dicembre 2026 prima della chiusura delle iscrizioni.

Contiene, pronti da riusare per l'edizione successiva:

- il bottone **Iscriviti ora** nella hero e il bottone fisso **Iscriviti** nell'header
- la sezione gialla `#iscrizioni` con il testo completo e il bottone *Vai al modulo*
- la sezione `#form`: modulo di candidatura Formspree con tutti i campi, le label,
  i testi di aiuto, i contatori di parole e le checkbox di consenso
- la sezione arancio `#finalcta` con la call to action finale
- il JavaScript di invio del form e il conteggio parole delle textarea
- il blocco `offers` di JSON-LD con la quota di iscrizione di 20,00 €

Questa cartella non viene pubblicata: `netlify.toml` serve solo `site/`.

Per riattivare le iscrizioni l'anno prossimo si riportano le sezioni in
`site/index.html` aggiornando date, anno e, nel JavaScript, l'array `boundaries`
che disegna le onde di separazione fra una sezione e l'altra.

Il backend resta in piedi: la function `netlify/functions/send-autoresponse.js`
e la redirect `/api/autoresponse` non sono state toccate, e l'endpoint Formspree
`https://formspree.io/f/mojzzgrw` è ancora attivo.
