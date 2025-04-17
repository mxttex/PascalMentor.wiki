# ***PascalMentor***

# **Scopo del Progetto**

PascalMentor è una piattaforma progettata per offrire ripetizioni online, accessibile tramite un’app mobile sviluppata con Flutter e un sito web realizzato con VueJS. Il sistema prevede un’autenticazione con due ruoli distinti: studente e insegnante.  
 Gli insegnanti possono creare eventi con dettagli come orario, durata, materia e argomento, mentre gli studenti possono iscriversi a questi eventi. Al termine della lezione, gli studenti possono lasciare una recensione per l'insegnante, suggerendo miglioramenti e assegnando un voto. Questo meccanismo di feedback consente agli studenti di trovare gli insegnanti più preparati e adatti alle loro necessità.  
 Tutti i dati degli utenti sono archiviati in un database sicuro, con criptando le informazioni sensibili. È inoltre prevista l'integrazione di un chatbot per fornire assistenza in tempo reale.

## **Architettura, Framework Utilizzati e Linguaggi**

### **Frontend (Web):**

* **VueJS**: Framework per creare il sito web.

* **Bootstrap**: Utilizzato per il layout responsive e lo stile delle pagine.

* **VueRouter**: Gestisce la navigazione per rendere l’applicazione una Single Page Application.

### **Frontend (Mobile):**

* **Flutter**: Framework per lo sviluppo dell'app mobile, permettendo l'implementazione sia su Android che su iOS.

### **Backend:**

* **NodeJS**: Backend basato su JavaScript.

* **Express**: Utilizzato per costruire le API.

* **SQL Server**: Database relazionale scelto per la gestione dei dati.

* **JSON Web Token (JWT)**: Per gestire l’autenticazione e la sicurezza degli utenti.

## **Librerie Utilizzate**

### **Frontend (Web):**

* **CryptoJS**: Per criptare la password dell'utente prima di salvarla nel database.

* **Bootstrap**: Per il design e layout responsivo.

* **VueRouter**: Per gestire la navigazione e il routing dell’applicazione web.

### **Frontend (Mobile):**

* **Crypto**: Per criptare la password dell'utente.

* **CoolAlert**: Per visualizzare avvisi e notifiche.

* **Http**: Per inviare richieste di registrazione e login.

### **Backend:**

* **Express**: Per la gestione delle API e delle rotte.

* **MSSQL**: Per connettersi al database e interagire con esso.

* **CORS**: Per gestire le richieste provenienti da altre origini (Cross-Origin Resource Sharing).

* **JWT (JSON Web Token)**: Per la gestione della sicurezza e dell'autenticazione.

## **Punti Salienti del Codice**

Il codice e’ tutto visibile alla seguente repo → https://github.com/mxttex/PascalMentor.git

### **Backend \- API**

**POST /api/registerStudent**

* **Scopo**: Registra un nuovo studente nel database.

* **Input**: Dati dello studente (nome, cognome, email, password, indirizzo, data di nascita).

* **Processo**: I dati vengono salvati nel database tramite la funzione **AddNewStudent**.

* **Output**: Una risposta JSON con i dettagli dello studente registrato, oppure un errore.

**POST /api/registerTeacher**

* **Scopo**: Registra un nuovo insegnante nel database.

* **Input**: Dati dell'insegnante (nome, cognome, email, password, data di nascita).

* **Processo**: I dati vengono salvati nel database tramite la funzione **AddNewTeacher**.

* **Output**: Una risposta JSON con i dettagli dell'insegnante registrato, oppure un errore.

**POST /api/log**

* **Scopo**: Effettua il login per studenti e insegnanti.

* **Input**: Email e password.

* **Processo**: Verifica le credenziali tramite la funzione **TryToLog**. Se le credenziali sono valide, viene generato un token JWT, che ha una scadenza di 168 ore (1 settimana), e impostato come cookie HTTP-only.

* **Output**: Successo: Tipo di utente (studente o insegnante) e ID utente. Errore: Messaggio di errore.

**GET /api/seePersonalData**

* **Scopo**: Recupera i dati personali dell'utente autenticato.

* **Input**: Token JWT nel cookie.

* **Processo**: Verifica il token tramite la funzione **verifyToken**. Se il token è valido, restituisce i dati dell'utente.

* **Output**: I dati dell'utente autenticato, oppure un errore (401 \- Token non valido).

**POST /api/createEvent**

* **Scopo**: Crea un nuovo evento (ripetizione).

* **Input**: Dettagli dell'evento (materia, data, orario, note, ecc.).

* **Processo**: I dettagli dell'evento vengono salvati nel database tramite la funzione **CreateNewEvent**.

* **Output**: Dettagli dell'evento creato, oppure un errore (400 \- Bad Request).

**GET /api/logout**

* **Scopo**: Effettua il logout dell'utente.

* **Processo**: Rimuove il cookie contenente il token JWT.

* **Output**: Stato 200 con il messaggio "Logout avvenuto con successo", oppure un errore (400 \- Bad Request).

### **Frontend \- Vue.js**

**File: globalVariables.js**  
 Questo file contiene variabili condivise tra i componenti Vue, gestendo informazioni comuni come le credenziali di accesso.

### **Componenti principali:**

* **LoginForm.vue**: Gestisce il login dell'utente. Invia una richiesta **POST** a **/api/log** con le credenziali inserite.

* **RegisterStudentForm.vue**: Gestisce la registrazione di uno studente. Invia una richiesta **POST** a **/api/registerStudent**.

* **RegisterTeacherForm.vue**: Gestisce la registrazione di un insegnante. Invia una richiesta **POST** a **/api/registerTeacher**.

* **Navbar.vue**: Barra di navigazione che cambia dinamicamente in base al ruolo dell'utente (studente o insegnante).

* **CreaEvento.vue**: Permette agli insegnanti di creare eventi. Invia una richiesta **POST** a **/api/createEvent** con i dettagli dell'evento.

* **PersonalArea.vue**: Visualizza i dati dell'utente autenticato, ottenuti tramite una richiesta **GET** a **/api/seePersonalData**.

* **Home.vue**: Pagina di benvenuto e punto di accesso alla piattaforma.

### **Mobile \- Flutter**

L'app mobile sviluppata con **Flutter** consente agli utenti di registrarsi, fare login e interagire con il backend. E’ ancora indietro dal punto dello sviluppo

**File principali:**

* **main.dart**: Punto di ingresso dell'app, che definisce la navigazione tra le varie schermate come login, home per studenti e insegnanti.

* **login\_page.dart**: Pagina iniziale per la selezione del ruolo (studente o insegnante) e per il login.

* **main\_studente.dart**: Home dello studente, con le funzionalità specifiche per gli studenti.

* **main\_insegnante.dart**: Home dell'insegnante, con funzionalità per creare eventi e gestire la propria attività.

* **form\_registrazione\_studente.dart**: Form di registrazione per lo studente. Invia una richiesta **POST** a **/registerStudent**.

* **form\_registrazione\_insegnante.dart**: Form di registrazione per l'insegnante. Invia una richiesta **POST** a **/registerTeacher**.

