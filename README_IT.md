# Life Tracker by Bonn

<div align="center">

**La tua salute, tutto in un posto**

[![Apri l'App](https://img.shields.io/badge/APRI_LIFE_TRACKER-4285F4?style=for-the-badge&logo=google-chrome&logoColor=white&labelColor=1a73e8)](https://personal-health-by-bonn.web.app) &nbsp; [![Prova la Demo](https://img.shields.io/badge/PROVA_LA_DEMO-14957F?style=for-the-badge&logo=googlechrome&logoColor=white)](https://personal-health-by-bonn.web.app) &nbsp; [![Guida utente](https://img.shields.io/badge/GUIDA_UTENTE-294870?style=for-the-badge)](./USER_GUIDE_IT.md)

<sub>Per la demo non serve registrarsi: apri l'app e tocca <b>Prova la demo</b> nella schermata di accesso.</sub>

Installabile come app &nbsp;·&nbsp; Sincronizzazione cloud &nbsp;·&nbsp; Funziona offline &nbsp;·&nbsp; Tema chiaro e scuro

[![English Version](https://img.shields.io/badge/🇬🇧_English_Version-4A90E2?style=flat-square)](./README.md) &nbsp; [![Security Policy](https://img.shields.io/badge/Sicurezza-green?style=flat-square)](./SECURITY_IT.md)

</div>

---

## Indice

- [Cos'è Life Tracker](#cosè-life-tracker)
- [Screenshot](#screenshot)
- [Primi passi](#primi-passi)
- [Funzionalità principali](#funzionalità-principali)
- [Life Tracker per gli assistenti AI (MCP)](#life-tracker-per-gli-assistenti-ai-mcp)
- [Tecnologie](#tecnologie)
- [Privacy e sicurezza](#privacy-e-sicurezza)
- [FAQ](#faq)
- [Supporto](#supporto)
- [Autore e licenza](#autore-e-licenza)

---

## Cos'è Life Tracker

**Life Tracker** è una web app gratuita per monitorare la propria salute. Peso, circonferenze, sonno, battito, glicemia, pressione, pasti, acqua e vizi, allenamenti, passi, calorie e medicine stanno in un'unica applicazione, su qualsiasi dispositivo, senza installare niente da uno store.

Ciò che inserisci viene analizzato per te: tendenze, plateau, confronti fra periodi e relazioni fra le tue abitudini (per esempio sonno e peso). Puoi stampare un riepilogo per il medico, ricevere promemoria push per le medicine e, se vuoi, fare domande sui tuoi dati a un assistente AI.

Questo repository contiene la documentazione dell'app: il codice sorgente è privato. Ogni sezione è spiegata passo per passo nella **[guida utente](./USER_GUIDE_IT.md)**.

> Life Tracker è un diario personale, non un dispositivo medico. Le sue classificazioni sono indicazioni generali e non sostituiscono il tuo medico.

<div align="center">

<img src="./docs/assets/dashboard.png" alt="Dashboard di Life Tracker: monitoraggio del peso con grafico di tendenza, BMI e insight" width="820">

</div>

---

## Screenshot

<table>
  <tr>
    <td colspan="2" align="center"><img src="./docs/assets/insights.png" alt="Insight automatici: analisi settimanale, tendenza mensile, velocità di progresso e riconoscimento dei plateau" width="560"><br><sub>Insight e tendenze automatiche dai tuoi dati</sub></td>
  </tr>
  <tr>
    <td align="center" width="50%"><img src="./docs/assets/login.png" alt="Schermata di accesso e registrazione" width="420"><br><sub>Accesso e registrazione</sub></td>
    <td align="center" width="50%"><img src="./docs/assets/heart-rate.png" alt="Grafico della media giornaliera del battito" width="420"><br><sub>Battito, media giornaliera</sub></td>
  </tr>
  <tr>
    <td align="center" width="50%"><img src="./docs/assets/sleep.png" alt="Grafico dell'andamento delle ore di sonno" width="420"><br><sub>Andamento delle ore di sonno</sub></td>
    <td align="center" width="50%"><img src="./docs/assets/steps.png" alt="Grafico dei passi giornalieri con linea dell'obiettivo" width="420"><br><sub>Passi giornalieri con obiettivo</sub></td>
  </tr>
  <tr>
    <td align="center" width="50%"><img src="./docs/assets/calories.png" alt="Grafico delle calorie bruciate" width="420"><br><sub>Calorie bruciate</sub></td>
    <td align="center" width="50%"><img src="./docs/assets/mobile.png" alt="Layout mobile della dashboard del peso" width="240"><br><sub>Layout mobile</sub></td>
  </tr>
</table>

---

## Primi passi

1. **Provala senza account.** Apri **[personal-health-by-bonn.web.app](https://personal-health-by-bonn.web.app)** e tocca **Prova la demo**. Ottieni l'app completa piena di dati di esempio: aggiungi, modifica ed elimina quello che vuoi. Niente esce dalla scheda del browser e tutto sparisce quando la chiudi. Il banner in alto ha **Esci dalla demo** e **Registrati**.
2. **Registrati** con email e password, poi apri il link dell'email di verifica.
3. **Installala** (facoltativo, consigliato sul telefono): su Android scegli **Installa app** dal menu di Chrome, su iPhone usa Condividi > **Aggiungi alla schermata Home** in Safari, sul computer fai clic sull'icona di installazione nella barra degli indirizzi. Su iPhone i promemoria delle medicine funzionano solo dall'app installata.
4. **Compila il profilo** dal menu del profilo: data di nascita, genere, livello di attività, condizioni mediche. Nella scheda del peso imposta altezza, peso obiettivo e data obiettivo. Da questi l'app calcola il BMI e il fabbisogno calorico giornaliero.
5. **Inizia a registrare.** L'app ha sei schede: **Oggi**, **Peso Corporeo**, **Parametri Vitali**, **Dieta**, **Allenamento**, **Medicine**. Peso, glicemia, pressione e calorie bruciate tengono un record al giorno: un secondo valore per lo stesso giorno chiede se sostituire il primo.
6. **Nascondi ciò che non usi** con **Ordina e nascondi sezioni**, in ogni scheda tranne Oggi.

Hai dati in un'altra app? Usa **Importa uno storico** nella scheda Parametri Vitali (CSV, vedi la [guida](./USER_GUIDE_IT.md#12-importare-ed-esportare)).

---

## Funzionalità principali

### Oggi

- Ciò che hai registrato oggi, con l'inserimento rapido
- Un riepilogo della tua settimana
- Una **mappa della costanza** degli ultimi 12 mesi: un quadrato per giorno, più scuro quando hai registrato più metriche

### Peso e circonferenze

- Grafico dell'andamento con filtri per settimana, mese e anno, calendario mensile colorato in base ai progressi verso l'obiettivo
- BMI con categoria e intervallo ideale, peso obiettivo con data obiettivo
- Analisi avanzata: analisi settimanale, tendenza mensile, velocità di progresso, riconoscimento dei plateau
- **Circonferenze**: vita, collo e fianchi, con rapporto vita-altezza e stima della massa grassa
- **Insight incrociati**: sonno e peso, passi e pressione, alcol e sonno, calorie e peso, passi e glicemia, mostrati solo quando i tuoi dati li sostengono

### Parametri vitali

- **Sonno**: ore e minuti, oppure orario di letto e risveglio, con la qualità e insight su orari, regolarità e tendenze
- **Battito**: più misure al giorno, grafici della media giornaliera e di minimo/massimo
- **Glicemia** e **pressione**: classificazione di ogni misura e storico completo
- **Soglie di avviso**: minimo e massimo tuoi per glicemia, sistolica, diastolica e peso, con un avviso quando un valore esce dall'intervallo
- **Riepilogo per il medico**: un report stampabile del periodo che scegli, che puoi anche salvare in PDF

### Dieta

- **Piano alimentare**: piano settimanale con alternative per ogni pasto, ingredienti e calorie
- **Diario alimentare**: ciò che hai mangiato davvero, con peso, quantità e calorie
- **Acqua e vizi**: contatori giornalieri di acqua, caffè, sigarette e alcol, con medie e grafici

### Allenamento

- **Catalogo esercizi**: 1.324 esercizi con istruzioni testuali in italiano o in inglese, ricerca con suggerimenti mentre scrivi, filtri, preferiti
- **Schede di allenamento** per giorno della settimana, con serie, ripetizioni e carico
- **Sessione di allenamento dal vivo**: parti da una scheda, registri ogni serie, la riprendi più tardi o da un altro dispositivo; lo schermo resta acceso mentre ti alleni
- **Suggerimenti di progressione**: carico successivo, riconoscimento dello stallo, scarico
- **Allenamenti fatti** per qualsiasi altro sport, in un unico storico insieme alle sessioni
- **Passi giornalieri** con obiettivo e distanza stimata, **calorie bruciate** con il fabbisogno calorico e il deficit o surplus necessario per arrivare all'obiettivo

### Medicine

- Medicine con dosaggio, ora, note, medico e programmazione (ogni 8 ore, ogni giorno, ogni X giorni, ogni settimana, ogni mese), pianificate per i prossimi 3 mesi
- **Promemoria push**, anche ad app chiusa, con **Presa** e **Rimanda 10 min** direttamente nella notifica
- **Presa** e **Annulla** su ogni dose, e la prossima medicina in evidenza in alto

### I tuoi dati

- **Esportazione CSV** in ogni sezione, **importazione CSV** di peso, glicemia, pressione, passi e calorie
- Cancellazione dell'account dal profilo, con tutti i suoi dati
- **Italiano e inglese**, cambio immediato
- **Tema chiaro, scuro o automatico**
- **Funziona offline**: ciò che inserisci senza connessione viene inviato quando torna

---

## Life Tracker per gli assistenti AI (MCP)

Una funzione avanzata e facoltativa. **LifeTracker MCP** è un piccolo programma che gira sul tuo computer e permette a un assistente AI compatibile con MCP (Claude Code, Claude Desktop e altri) di rispondere a domande sui tuoi dati di Life Tracker: "com'è andata la pressione questo mese?", "quali medicine ho preso questa settimana?".

> **Stato: esempio, sviluppato per uso personale.** LifeTracker MCP è nato per collegare Life Tracker al mio assistente personale e per ora lo uso solo io. La release è pubblica come esempio di cosa si può fare con i propri dati di salute e un assistente AI, non come servizio supportato: nessuna garanzia di supporto, aggiornamenti o continuità. Se vuoi usarlo con il tuo account, [scrivimi](https://github.com/AndreaBonn/LifeTrackByBonn/issues/new) prima di attivarlo: le letture del database hanno un limite giornaliero condiviso con l'app.

- In mezzo non c'è nessun server di Life Tracker: il programma accede con il tuo account, legge solo i tuoi dati e segue le stesse regole di sicurezza dell'app.
- **Di base legge soltanto.** La scrittura (aggiungere misure e voci del diario, segnare le dosi come prese) è spenta finché non la accendi, e anche allora ogni scrittura passa da un'anteprima e dal tuo sì. Non cancella mai niente.
- Richiede Node.js 20 o successivo, su Linux o macOS (Windows tramite WSL).

```bash
mkdir -p ~/.local/share/lifetracker-mcp && cd ~/.local/share/lifetracker-mcp
curl -LO https://github.com/AndreaBonn/LifeTrackByBonn/releases/latest/download/lifetracker-mcp.mjs
curl -LO https://github.com/AndreaBonn/LifeTrackByBonn/releases/latest/download/lifetracker-mcp.mjs.sha256
sha256sum -c lifetracker-mcp.mjs.sha256      # macOS: shasum -a 256 -c lifetracker-mcp.mjs.sha256
node lifetracker-mcp.mjs init                # chiede email, password e i valori del progetto
```

I valori che chiede `init`, come registrarlo in Claude Code o Claude Desktop, le domande da provare, come accendere la scrittura e i rischi da conoscere prima di usarlo con dati di salute sono nel **[capitolo 16 della guida utente](./USER_GUIDE_IT.md#16-life-tracker-e-gli-assistenti-ai-mcp)**.

---

## Tecnologie

- **Frontend**: JavaScript vanilla, HTML5, CSS3, senza framework né build
- **Backend**: Firebase (Firestore, Authentication, Cloud Functions, Hosting, Cloud Messaging per le notifiche push)
- **Grafici**: Chart.js
- **Architettura**: PWA installabile con Service Worker e persistenza offline
- **Sicurezza**: regole di sicurezza Firestore con isolamento per utente e validazione dei dati
- **Server MCP**: Node.js, un file solo senza dipendenze da installare

---

## Privacy e sicurezza

- **Isolamento degli utenti** - ogni account legge e scrive solo i propri dati, lo impongono le regole del database
- **Cifratura** - i dati viaggiano su HTTPS e sono cifrati a riposo da Firebase, in data center europei
- **Nessuna condivisione** - i tuoi dati non vengono mai venduti, condivisi né usati per la pubblicità
- **Nomi delle medicine riservati** - i promemoria push portano solo codici opachi; il nome lo mostra il tuo dispositivo
- **Cancellazione** - puoi cancellare dal profilo l'account e tutti i suoi dati

Per i dettagli, vedi la [Politica di sicurezza](./SECURITY_IT.md).

---

## FAQ

### È davvero gratis?

Sì. Niente abbonamenti, acquisti in-app o pubblicità. Le donazioni sono benvenute e del tutto facoltative.

### Devo installare qualcosa?

No, funziona nel browser. Puoi aggiungerla alla schermata Home per usarla come un'app, e su iPhone serve per i promemoria delle medicine.

### Funziona offline?

Sì, dopo la prima visita online. Ciò che inserisci offline resta sul dispositivo e si sincronizza quando torni online. Accesso, attivazione dei promemoria e cancellazione dell'account richiedono la connessione.

### Posso usarla su più dispositivi?

Sì, i dati stanno nel tuo account e compaiono su ogni dispositivo da cui accedi. I promemoria vanno attivati su ogni dispositivo.

### Si sincronizza con Google Fit?

Non più: l'integrazione con Google Fit è stata rimossa. I dati sincronizzati in passato restano nel tuo account. Per portare dentro dati da altre app usa l'importazione CSV.

### Posso esportare i miei dati?

Sì, ogni sezione ha un pulsante **Esporta CSV**.

### Come cancello l'account?

Profilo, **Zona Pericolosa**, **Elimina Account**. Confermi due volte, la seconda con la password. Tutto viene cancellato e non si torna indietro.

### Posso collegare un assistente AI?

Sì, in forma sperimentale, con LifeTracker MCP: vedi [sopra](#life-tracker-per-gli-assistenti-ai-mcp).

---

## Supporto

- **Guida utente**: [USER_GUIDE_IT.md](./USER_GUIDE_IT.md), ogni sezione passo per passo
- **Bug e idee**: apri una [issue](https://github.com/AndreaBonn/LifeTrackByBonn/issues/new); la [Guida al feedback](./FEEDBACK_IT.md) dice cosa includere
- **Problemi di sicurezza**: non aprire una issue pubblica, vedi la [Politica di sicurezza](./SECURITY_IT.md)
- **Stella**: lascia una stella se Life Tracker ti è stato utile!

---

## Autore e licenza

**Life Tracker** è creato e mantenuto da **[Andrea Bonacci](https://github.com/AndreaBonn)**.

### Licenza

Il codice sorgente di Life Tracker è **privato** e non viene distribuito pubblicamente. La web app è **gratuita** per uso personale, e LifeTracker MCP si può eseguire in copie non modificate per uso personale con il proprio account.

**Cosa puoi fare:**
- Usare l'app gratuitamente per scopi personali
- Eseguire LifeTracker MCP sul tuo computer con il tuo account
- Condividere il link con amici e familiari
- Suggerire miglioramenti e nuove funzionalità

**Cosa non puoi fare:**
- Copiare, modificare o distribuire il codice sorgente o LifeTracker MCP
- Creare versioni derivate o cloni dell'applicazione
- Usare l'app per scopi commerciali senza autorizzazione

Per maggiori dettagli, vedi il file [LICENSE.md](./LICENSE.md).

---

## Sostieni il progetto

Life Tracker è gratuito. Se ti è utile e vuoi ricambiare, puoi lasciare una mancia tramite PayPal. L'importo lo scegli tu ed è del tutto facoltativo.

<div align="center">

[![Dona con PayPal](https://img.shields.io/badge/Dona-PayPal-00457C?logo=paypal&logoColor=white&style=for-the-badge)](https://paypal.me/AndreaBonacci19)

</div>

---

<div align="center">

### [APRI LIFE TRACKER](https://personal-health-by-bonn.web.app)

**Nessuna installazione · Funziona su tutti i dispositivi · Dati al sicuro nel cloud**

---

Se Life Tracker ti è stato utile, lascia una stella a questo repository!

Dai un'occhiata anche ai miei altri progetti su **[GitHub](https://github.com/AndreaBonn)**.

---

**© 2025-2026 Andrea Bonacci - Tutti i diritti riservati**

[![English Version](https://img.shields.io/badge/🇬🇧_English_Version-4A90E2?style=flat-square)](./README.md) &nbsp; [![Security Policy](https://img.shields.io/badge/Sicurezza-green?style=flat-square)](./SECURITY_IT.md)

</div>
