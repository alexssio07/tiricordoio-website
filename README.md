<p align="center">
  <img src="favicon.png" alt="Ti ricordo io!" width="96">
</p>

<h1 align="center">Ti ricordo io!</h1>

<p align="center">
  <strong>L'app che ricorda le scadenze di tutta la famiglia.</strong><br>
  <a href="https://www.tiricordoio.it/">www.tiricordoio.it</a>
</p>

---

Bollo, assicurazione, revisione, bollette, documenti e abbonamenti: le inserisci una volta e **Ti ricordo io!** ti avvisa al momento giusto. Per te e per tutta la famiglia.

Questo repository contiene il sito di presentazione dell'app.

![Home del sito](screenshots/desktop-hero.png)

## Cosa fa l'app

- **Tutte le scadenze in un posto solo:** auto (bollo, RC, revisione), documenti, bollette, abbonamenti, palestra e molto altro.
- **Promemoria quando vuoi tu:** un mese prima, una settimana prima o il giorno stesso, anche nel tuo Google Calendar o nel calendario dell'iPhone.
- **Foto del documento:** per l'auto basta una foto del libretto e le date si calcolano da sole. Il testo viene letto sul telefono, senza inviare la foto a nessun server.
- **Assistente intelligente:** scrivi una frase e diventa un promemoria, grazie all'IA integrata nel telefono.
- **Gruppo famiglia:** un'unica lista condivisa, ognuno vede e aggiunge le scadenze di casa.
- **Bollette e offerte:** quando sta per finire il prezzo bloccato di luce o gas, l'app confronta la tua bolletta con le offerte pubbliche del mercato.
- **Abbonamenti sotto controllo:** quanto spendi ogni mese e ogni anno.
- **Privacy prima di tutto:** nessun account con email e password, dati cifrati sul telefono.

| Come funziona | Bollette e offerte |
| --- | --- |
| ![Come funziona](screenshots/desktop-come-funziona.png) | ![Bollette](screenshots/desktop-bollette.png) |

<p align="center">
  <img src="screenshots/mobile-hero.png" alt="Il sito da smartphone" width="280">
</p>

## L'app

<p align="center">
  <img src="screenshots/app-home.jpg" alt="Home con la prossima scadenza" width="200">
  <img src="screenshots/app-scansiona.jpg" alt="Scansione del documento" width="200">
  <img src="screenshots/app-famiglia.jpg" alt="Gruppo famiglia" width="200">
</p>
<p align="center">
  <img src="screenshots/app-bollette.jpg" alt="Bollette luce e gas" width="200">
  <img src="screenshots/app-medaglie.jpg" alt="Medaglie" width="200">
</p>

## Disponibilità

- **Android:** in pubblicazione su Google Play.
- **iPhone:** è la prossima tappa.

## Tecnologie

**Sito web (questo repository)**

- HTML5, CSS3, JavaScript (sito statico, senza framework)
- Cloudflare Workers (hosting dei file statici)

**App**

- C# e .NET MAUI
- IA sul dispositivo (Gemini Nano / Apple Intelligence) e lettura del testo dalle foto direttamente sul telefono
- Archivio locale cifrato, copia cifrata su Cloudflare e backup su Google Drive
- Google Play Billing per gli abbonamenti
- Openapi per i dati del veicolo dalla targa

---

<p align="center"><strong>By Claude AI</strong></p>
