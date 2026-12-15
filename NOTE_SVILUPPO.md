# Ti ricordo io! — Landing page

Sito statico (HTML + CSS + un po' di JavaScript), nessun build necessario.

## File

- `index.html` — la landing page
- `privacy.html` — informativa privacy (bozza: falla rivedere prima del lancio; il Play Store chiede un link a una privacy policy).
  Dal 10 dicembre 2026 nomina Openapi S.p.A. per la ricerca dalla targa: prima di attivarla con i dati veri serve l'accordo sul trattamento dei dati (DPA) con Openapi.
- `favicon.svg` — icona del sito (calendario con campanella)

## Prima di pubblicare

1. In `index.html` cerca `id="playLink"` e metti il link Google Play al posto di `#`.
   Anche i pulsanti che puntano a `#scarica` portano lì.
2. Sostituisci `info@tiricordoio.it` (in `index.html` e `privacy.html`) con la tua email vera.

## Come pubblicarlo gratis

### GitHub Pages
1. Crea un repository (es. `tiricordoio-sito`) e carica questi file nella radice.
2. Settings → Pages → Source: "Deploy from a branch", branch `main`, cartella `/ (root)`.
3. Dopo un paio di minuti il sito è su `https://<tuo-utente>.github.io/tiricordoio-sito/`.

### Netlify (ancora più veloce)
1. Vai su app.netlify.com/drop.
2. Trascina questa cartella nella pagina: il sito è online con un indirizzo `*.netlify.app`.

### Dominio tuo (opzionale)
Compra un dominio (es. `tiricordoio.it`) e collegalo da GitHub Pages o Netlify (sezione "Custom domain").

## Aggiornamenti

- 10 dic 2026: sezione «Bollette» (confronto con le offerte del Portale Offerte e pulsante «Paga»), nuove voci nei piani Free e Pro (offerte, pagamenti, dati dalla targa), tre domande frequenti nuove, informativa privacy con guida foto, offerte, pagamenti e ricerca dalla targa. Allineato all'app 0.31.
- 10 dic 2026 (2): sezione «Hai già il tuo metodo?» con tabella memoria / calendario / app e slogan; etichetta «Novità» nell'apertura verso le offerte luce e gas; sezione Bollette spostata dopo «Come funziona» con il titolo «La tua bolletta contro tutte le offerte del mercato»; piani Business Team (10 persone), Azienda (30), Azienda+ (oltre 30, a persona), indicati come «in sviluppo»; nuova domanda sul calendario.
- 15 dic 2026: nuova pagina `faq.html` con tutte le domande divise per argomento; in home restano le 6 più richieste con il pulsante «Tutte le domande». Piani Business tolti dalla pagina: al loro posto «Ti serve un piano su misura?» con email diretta e un modulo che prepara l'email nell'app di posta (sito statico, nessun server). Quarto passo in «Come funziona»: «Paga e non ci pensi più». Calendario d'esempio con 15 scadenze. Titolo privacy ammorbidito in «I tuoi dati restano con te».
