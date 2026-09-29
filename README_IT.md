# Life Tracker by Bonn

<div align="center">

**La tua salute, tutto in un posto**

[![Apri l'App](https://img.shields.io/badge/APRI_LIFE_TRACKER-4285F4?style=for-the-badge&logo=google-chrome&logoColor=white&labelColor=1a73e8)](https://personal-health-by-bonn.web.app) &nbsp; [![Prova la Demo](https://img.shields.io/badge/PROVA_LA_DEMO-14957F?style=for-the-badge&logo=googlechrome&logoColor=white)](https://personal-health-by-bonn.web.app)

<sub>Senza registrazione: apri l'app e tocca <b>Prova la demo</b> nella schermata di accesso.</sub>

Installabile come app &nbsp;·&nbsp; Sincronizzazione cloud &nbsp;·&nbsp; Funziona offline

[![English Version](https://img.shields.io/badge/🇬🇧_English_Version-4A90E2?style=flat-square)](./README.md) &nbsp; [![Security Policy](https://img.shields.io/badge/Sicurezza-green?style=flat-square)](./SECURITY_IT.md)

</div>

---

## Indice

- [Cos'è Life Tracker](#cosè-life-tracker)
- [A cosa serve](#a-cosa-serve)
- [Screenshot](#screenshot)
- [Come si usa](#come-si-usa)
- [Funzionalità principali](#funzionalità-principali)
- [Tecnologie](#tecnologie)
- [Privacy e sicurezza](#privacy-e-sicurezza)
- [Domande frequenti](#domande-frequenti)
- [Supporto](#supporto)
- [Autore e licenza](#autore-e-licenza)

---

## Cos'è Life Tracker

**Life Tracker** è una Progressive Web App (PWA) gratuita e completa per il monitoraggio della salute personale. Registra peso, sonno, calorie, passi, parametri vitali, pasti e medicine in un'unica applicazione, accessibile da qualsiasi dispositivo senza installare nulla.

Ogni dato inserito viene analizzato automaticamente per offrirti **insights personalizzati**, **correlazioni tra le tue abitudini** e **suggerimenti concreti** per migliorare il tuo benessere.

<div align="center">

<img src="./docs/assets/dashboard.png" alt="Dashboard di Life Tracker: monitoraggio del peso con grafico di andamento, BMI e insight" width="820">

</div>

---

## A cosa serve

Life Tracker è pensato per chi vuole:

- **Monitorare la propria salute** in modo completo e organizzato
- **Raggiungere obiettivi** di peso, fitness e benessere
- **Capire le proprie abitudini** attraverso analisi automatiche e correlazioni
- **Avere tutto in un posto** senza dover usare app diverse per peso, sonno, calorie e passi
- **Sincronizzare i dati** con Google Fit per un tracciamento automatico
- **Visualizzare i progressi** con grafici chiari e interattivi
- **Ricevere suggerimenti** personalizzati basati sui propri dati

### Perché è utile

- **Tutto in un posto** - non serve saltare tra app diverse
- **Insights automatici** - l'app analizza i tuoi dati e ti mostra pattern che non vedresti da solo
- **Grafici chiari** - visualizza l'andamento nel tempo con filtri per settimana, mese o anno
- **Obiettivi concreti** - imposta peso target, calorie giornaliere, passi e ore di sonno
- **Sincronizzazione Google Fit** - i dati del tuo telefono arrivano in automatico
- **Funziona ovunque** - su smartphone, tablet e desktop, anche offline
- **Gratuito e senza limiti** - nessun abbonamento, nessuna pubblicità

---

## Screenshot

<table>
  <tr>
    <td colspan="2" align="center"><img src="./docs/assets/insights.png" alt="Insight automatici: analisi settimanale, andamento mensile, velocità di progresso e rilevamento plateau" width="560"><br><sub>Insight e tendenze automatiche dai tuoi dati</sub></td>
  </tr>
  <tr>
    <td align="center" width="50%"><img src="./docs/assets/login.png" alt="Schermata di accesso e registrazione" width="420"><br><sub>Accesso e registrazione</sub></td>
    <td align="center" width="50%"><img src="./docs/assets/heart-rate.png" alt="Grafico dei battiti cardiaci medi giornalieri" width="420"><br><sub>Battiti cardiaci, media giornaliera</sub></td>
  </tr>
  <tr>
    <td align="center" width="50%"><img src="./docs/assets/sleep.png" alt="Grafico dell'andamento delle ore di sonno" width="420"><br><sub>Andamento ore di sonno</sub></td>
    <td align="center" width="50%"><img src="./docs/assets/steps.png" alt="Grafico dei passi giornalieri con linea obiettivo" width="420"><br><sub>Passi giornalieri con obiettivo</sub></td>
  </tr>
  <tr>
    <td align="center" width="50%"><img src="./docs/assets/calories.png" alt="Grafico dell'andamento delle calorie bruciate" width="420"><br><sub>Calorie bruciate</sub></td>
    <td align="center" width="50%"><img src="./docs/assets/mobile.png" alt="Layout mobile della dashboard del peso" width="240"><br><sub>Layout mobile</sub></td>
  </tr>
</table>

---

## Come si usa

### Provala prima, senza account

Vuoi capire se Life Tracker fa per te prima di registrarti? Apri **[personal-health-by-bonn.web.app](https://personal-health-by-bonn.web.app)** e tocca **Prova la demo** nella schermata di accesso. Trovi l'app completa con dati di esempio: peso, sonno, allenamenti, pasti, medicine, insight. Puoi aggiungere, modificare e cancellare quello che vuoi. Nulla esce dalla scheda del browser e tutto sparisce quando la chiudi. Se ti convince, esci dalla demo e crea il tuo account.

### Registrazione

Vai su **[personal-health-by-bonn.web.app](https://personal-health-by-bonn.web.app)**, crea un account con email e password e verifica la tua email.

### Completa il profilo

Inserisci nome, data di nascita, genere, livello di attività fisica e peso desiderato. L'app calcola automaticamente il tuo fabbisogno calorico giornaliero (TDEE).

### Imposta i tuoi obiettivi

Definisci:
- **Peso target** - il peso che vuoi raggiungere
- **Calorie giornaliere** - obiettivo calorico basato sul tuo TDEE
- **Passi giornalieri** - quanti passi vuoi fare ogni giorno
- **Ore di sonno** - quanto vuoi dormire ogni notte

L'app userà questi valori per colorare i grafici e darti feedback in tempo reale.

### Inizia a registrare i tuoi dati

Ogni giorno puoi inserire:

- **Peso corporeo** - con storico completo e calcolo BMI
- **Ore di sonno** - con picker ore/minuti o orario preciso di addormentamento e sveglia
- **Calorie assunte** - con calcolo surplus/deficit rispetto al TDEE
- **Passi fatti** - con obiettivo personalizzato
- **Pressione sanguigna, frequenza cardiaca, glicemia** - parametri vitali con grafici dedicati
- **Acqua, caffè, alcol, sigarette** - contatori giornalieri con statistiche
- **Pasti consumati** - diario alimentare con peso, quantità e calorie
- **Medicine prese** - promemoria con rinnovo automatico ogni 3 mesi

### Collega Google Fit (opzionale)

Dalla sezione impostazioni puoi collegare il tuo account Google Fit. Da quel momento **peso, passi, calorie, sonno, glicemia, pressione, frequenza cardiaca e workout** verranno sincronizzati automaticamente in entrambe le direzioni.

### Leggi gli insights

L'app analizza automaticamente i tuoi dati e ti mostra:
- **Suggerimenti personalizzati** basati sui tuoi progressi
- **Correlazioni tra abitudini** (es. "dormi meglio nei giorni in cui cammini di più")
- **Confronti con periodi precedenti** (settimane e mesi)
- **Analisi avanzate** su 7 categorie per il sonno

---

## Funzionalità principali

### Peso corporeo

- Storico completo con grafico di andamento
- Calendario mensile con codice colore (verde = miglioramento, rosso = allontanamento dall'obiettivo)
- Calcolo automatico del BMI (Indice di Massa Corporea)
- Impostazione peso target con data obiettivo
- Modifica ed eliminazione dati storici

### Sonno avanzato

- Registra le ore dormite con picker intuitivo ore/minuti
- Oppure inserisci gli orari precisi di addormentamento e sveglia
- Sistema di insights su **7 categorie**:
  - Pattern di orario
  - Qualità percepita
  - Consistenza
  - Correlazioni con altri dati (peso, calorie)
  - Raccomandazioni personalizzate
  - Trend nel tempo
  - Confronti settimanali

### Parametri vitali

- **Pressione sanguigna** - con classificazione automatica (ottimale, normale, ipertensione)
- **Frequenza cardiaca** - con grafici giornalieri e aggregati
- **Glicemia** - con categorie (bassa, normale, prediabete, diabete)
- Grafici dedicati per ogni parametro
- Storico completo con possibilità di modifica

### Calorie e TDEE

- Calcolo automatico del **TDEE** (Total Daily Energy Expenditure) basato sul tuo profilo
- Tracciamento giornaliero delle calorie assunte
- Insights su **surplus e deficit calorico**
- Modalità semplice (solo totale) o dettagliata (riposo + attività)
- Grafici con obiettivo personalizzato

### Piano alimentare e diario

- **Piano settimanale** - crea alternative per colazione, spuntini, pranzo e cena
- **Diario alimentare** - registra ciò che mangi davvero con peso, quantità e calorie
- **Ingredienti dettagliati** - aggiungi grammature precise per ogni alternativa
- **Export CSV** - esporta il piano alimentare completo

### Dieta dettagliata

- Contatori giornalieri per:
  - **Acqua** (bicchieri o litri)
  - **Caffè** (tazzine)
  - **Alcol** (unità)
  - **Sigarette** (numero)
- Statistiche settimanali e mensili
- Grafici di andamento nel tempo

### Attività fisica

- **Passi giornalieri** con obiettivo personalizzato
- **Piani di allenamento** personalizzati per giorno della settimana
- **Registro workout completati** con sport, durata e note
- Sincronizzazione automatica con Google Fit

### Medicine

- Promemoria per i farmaci con dosaggio, frequenza e orario
- **Rinnovo automatico ogni 3 mesi** - non dimenticare più di rifornire le tue medicine
- Notifiche quando una medicina sta per scadere
- Storico completo con date di inizio e fine

### Insights intelligenti

Il motore di analisi identifica:
- **Pattern nelle tue abitudini** (es. "dormi meno nei weekend")
- **Correlazioni tra dati diversi** (es. "pesi meno quando cammini di più")
- **Confronti tra periodi** (settimana corrente vs precedente, mese corrente vs precedente)
- **Suggerimenti personalizzati** basati sui tuoi progressi

### Google Fit

- Sincronizzazione **bidirezionale** di:
  - Peso corporeo
  - Passi giornalieri
  - Calorie bruciate
  - Ore di sonno
  - Glicemia
  - Pressione sanguigna
  - Frequenza cardiaca
  - Workout completati
- Autorizzazione OAuth 2.0 sicura
- Aggiornamento automatico dei dati

### Telegram

- Collega il tuo account Telegram per ricevere:
  - **Report settimanale** con i tuoi progressi
  - **Report mensile** con analisi dettagliate
- Notifiche automatiche via bot

### Personalizzazione

- **Scegli quali sezioni visualizzare** - nascondi quelle che non usi
- **Riordina le tab** - organizza l'interfaccia come preferisci
- **Cambio lingua istantaneo** - italiano e inglese con un click
- **Tema moderno** - design responsive e mobile-first

### Export dati

- Esporta tutti i tuoi dati in formato **CSV**
- Backup completo per ogni sezione
- Compatibile con Excel, Google Sheets e altri software

### PWA - Installabile e offline

- **Aggiungi alla schermata home** del tuo telefono come se fosse un'app nativa
- **Funziona anche senza connessione internet** grazie al Service Worker
- **Aggiornamenti automatici** quando torni online

---

## Tecnologie

Life Tracker è sviluppata con tecnologie moderne e affidabili:

- **Frontend**: JavaScript vanilla, HTML5, CSS3 (nessun framework, massima velocità)
- **Backend**: Firebase (Firestore, Authentication, Cloud Functions, Hosting)
- **Grafici**: Chart.js per visualizzazioni interattive
- **API**: Google Fit API per sincronizzazione fitness, Telegram Bot API per notifiche
- **Architettura**: PWA con Service Worker per supporto offline
- **Sicurezza**: Regole Firestore avanzate, autenticazione Firebase, validazione dati

---

## Privacy e sicurezza

La tua privacy è fondamentale:

- **Dati criptati** - tutti i dati sono protetti da Firebase
- **Isolamento utente** - ogni utente vede solo i propri dati
- **Autenticazione sicura** - Firebase Authentication con email e password
- **Regole di sicurezza** - Firestore Security Rules impediscono accessi non autorizzati
- **Nessuna condivisione** - i tuoi dati non vengono mai venduti o condivisi con terze parti
- **Backup automatico** - i dati sono salvati nel cloud e sincronizzati su tutti i dispositivi

Per maggiori dettagli, consulta la [Security Policy](./SECURITY_IT.md).

---

## Domande frequenti

### È davvero gratuito?

Sì, Life Tracker è **completamente gratuito** e senza limiti. Non ci sono abbonamenti, acquisti in-app o pubblicità.

### Devo installare qualcosa?

No, Life Tracker è una **Progressive Web App** - funziona direttamente nel browser. Puoi però aggiungerla alla schermata home del tuo telefono per usarla come un'app nativa.

### Funziona offline?

Sì, grazie al **Service Worker** puoi usare Life Tracker anche senza connessione internet. I dati verranno sincronizzati automaticamente quando torni online.

### Posso usarla su più dispositivi?

Sì, i tuoi dati sono salvati nel cloud e **sincronizzati automaticamente** su tutti i dispositivi dove accedi con lo stesso account.

### Come funziona la sincronizzazione con Google Fit?

Colleghi il tuo account Google Fit dalle impostazioni e autorizzi l'accesso. Da quel momento i dati vengono sincronizzati **automaticamente in entrambe le direzioni**.

### Posso esportare i miei dati?

Sì, puoi esportare tutti i tuoi dati in formato **CSV** per ogni sezione dell'app.

### È sicura?

Sì, Life Tracker usa **Firebase** per l'autenticazione e il database, con regole di sicurezza avanzate che impediscono accessi non autorizzati. I tuoi dati sono **criptati e protetti**.

---

## Supporto

Hai domande, suggerimenti o hai trovato un bug?

- **Feedback**: Consulta la [Guida Feedback](./FEEDBACK_IT.md) per tutti i modi di fornire feedback
- **Email**: Contattami tramite il mio profilo GitHub
- **Bug**: Apri una issue su questo repository
- **Stella**: Lascia una stella se Life Tracker ti è stato utile!

---

## Autore e licenza

**Life Tracker** è creata e mantenuta da **[Andrea Bonacci](https://github.com/AndreaBonn)**.

### Licenza

Il codice sorgente di Life Tracker è **privato** e non viene distribuito pubblicamente. Tuttavia, l'utilizzo dell'applicazione web è **completamente libero e gratuito** per uso personale.

**Cosa puoi fare:**
- Usare l'app gratuitamente per scopi personali
- Condividere il link con amici e familiari
- Suggerire miglioramenti e nuove funzionalità

**Cosa non puoi fare:**
- Copiare, modificare o distribuire il codice sorgente
- Creare versioni derivate o cloni dell'applicazione
- Usare l'app per scopi commerciali senza autorizzazione

Per maggiori dettagli, consulta il file [LICENSE.md](./LICENSE.md).

---

## Sostieni il progetto

Life Tracker è gratuita. Se ti è utile e vuoi contribuire, puoi lasciare un'offerta tramite PayPal. L'importo lo scegli tu ed è del tutto facoltativo.

<div align="center">

[![Dona con PayPal](https://img.shields.io/badge/Dona-PayPal-00457C?logo=paypal&logoColor=white&style=for-the-badge)](https://paypal.me/AndreaBonacci19)

</div>

---

<div align="center">

### [APRI LIFE TRACKER](https://personal-health-by-bonn.web.app)

**Nessuna installazione richiesta · Funziona su tutti i dispositivi · Dati sicuri nel cloud**

---

Se Life Tracker ti è stato utile, lascia una stella a questo repository!

Dai un'occhiata anche agli altri miei progetti su **[GitHub](https://github.com/AndreaBonn)**.

---

**© 2025-2026 Andrea Bonacci - Tutti i diritti riservati**

[![English Version](https://img.shields.io/badge/🇬🇧_English_Version-4A90E2?style=flat-square)](./README.md) &nbsp; [![Security Policy](https://img.shields.io/badge/Sicurezza-green?style=flat-square)](./SECURITY_IT.md)

</div>
