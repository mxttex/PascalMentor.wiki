## **PascalMentor**

### **Scopo del Progetto**

**PascalMentor** è una piattaforma progettata per offrire ripetizioni online, accessibile tramite un sito web realizzato con Vue.js. Il sistema prevede un’autenticazione con due ruoli distinti: **studente** e **insegnante**.

Gli **insegnanti** possono creare eventi specificando orario, durata, materia e argomento. Gli **studenti** possono registrarsi a questi eventi e, al termine della lezione, lasciare una **recensione** che include un voto e un commento. Il sistema di feedback è ora pienamente implementato e permette una valutazione continua della qualità delle lezioni.

Il sistema implementa anche:

* **Login automatico** nella stessa sessione tramite cookie JWT.  
* **Creazione e prenotazione completa** delle ripetizioni.  
* Conservazione sicura dei dati degli utenti, con criptazione delle informazioni sensibili.  
* Integrazione prevista di un chatbot per l’assistenza.

---

## **Architettura, Framework Utilizzati e Linguaggi**

### **Frontend (Web)**

* **Vue.js**: Framework principale per l’interfaccia utente.  
* **Bootstrap**: Per il design responsive.  
* **Vue Router**: Per la navigazione in stile SPA (Single Page Application).

### **Backend**

* **Node.js** con **Express**: Per la creazione delle API REST.  
* **SQL Server**: Database relazionale per memorizzare utenti, eventi e feedback.  
* **JWT (JSON Web Token)**: Per autenticazione e autorizzazione.

## **Librerie Utilizzate**

### **Frontend (Web)**

* **CryptoJS**: Per l'hashing della password.  
* **Bootstrap**: Per lo stile.  
* **Vue Router**: Per la gestione delle rotte SPA.

### **Backend**

* **Express**: Per la definizione delle rotte.  
* **MSSQL**: Per l'accesso al database.  
* **CORS**: Per abilitare richieste cross-origin.  
* **jsonwebtoken**: Per firmare e verificare token JWT.

## **Punti Salienti del Codice**

### **Backend \- API Principali**

#### **POST `/api/register`**

Registra un nuovo utente, salvando i dati nel database. La query SQL è diversa per studenti e insegnanti.

#### **POST `/api/log`**

Verifica credenziali e crea un token JWT (valido per 168 ore), memorizzato come cookie HTTP-only.

#### **GET `/api/seePersonalData`**

Recupera i dati personali dell’utente, validando il token ricevuto.

#### **POST `/api/createEvent`**

Permette agli insegnanti di creare una nuova ripetizione. Salva i dati dell’evento nel database.

#### **POST `/api/prenotaEvento`**

Permette agli studenti di prenotare una ripetizione. Collega l’utente all’evento nel database.

#### **GET `/api/logout`**

Cancella il cookie JWT per effettuare il logout.

#### **POST `/api/leaveFeedback`**

Permette agli studenti di lasciare una recensione con voto e commento per una lezione prenotata.

## **Frontend \- Componenti Vue.js**

### **`globalVariables.js`**

Contiene le variabili condivise, tra cui URL API e dati utente.

### **Componenti principali:**

* **`LoginForm.vue`**: Gestisce il login, con invio delle credenziali e gestione del token JWT.

* **`RegisterUser.vue`**: Gestisce la registrazione degli utenti.

* **`Navbar.vue`**: Menu di navigazione dinamico, cambia in base al ruolo.

* **`CreaEvento.vue`**: Permette agli insegnanti di creare eventi.

* **`PersonalArea.vue`**: Visualizza i dati personali, con possibilità di logout.

* **`PrenotaRipetizione.vue`**: Permette agli studenti di prenotare eventi.

* **`LeaveFeedback.vue`**: Consente agli studenti di lasciare recensioni per le lezioni seguite.

* **`Home.vue`**: Pagina di benvenuto.

  ##  **View reali di PascalMentor**

  ###  **`Home.vue`**

* **Contenuto reale**:  
   Mostra il componente `<SeePersonalRipetitions />`.  
* **Funzionalità**:  
  * Visualizza la lista delle ripetizioni personali dell'utente autenticato (studente o insegnante).

* **Componenti usati**:  
  * `SeePersonalRipetitions.vue`: mostra le lezioni prenotate o create.


  ###  **`SignInOrRegister.vue`**

* **Contenuto reale**:  
   Gestisce l'alternanza tra login e registrazione tramite uno stato `action`.  
* **Funzionalità**:  
  * Visualizza alternativamente:  
    * `LoginForm.vue`: per il login  
    * `RegisterUser.vue`: per la registrazione  
  * Usa la funzione `changeState` per passare da una schermata all'altra.

  ###  **`BookRipetition.vue`**

* **Contenuto reale**:  
  * Effettua una `fetch` al backend per ottenere le ripetizioni disponibili.  
  * Permette il filtro per materia (`selectedSubject`).  
* **Funzionalità**:  
  * Mostra una lista di lezioni disponibili da prenotare.  
  * Usa il componente `RipetitionCard.vue` per ogni evento.  
* **Componenti usati**:  
  * `RipetitionCard.vue`: mostra dettagli dell’evento.

### **`CreaEvento.vue`**

* **Contenuto reale**:  
  * Form per creare un nuovo evento da parte dell'insegnante.  
  * I dati del form includono: materia, data, orario, note e numero massimo di partecipanti.  
* **Funzionalità**:  
  * Invia i dati al backend (`/api/createEvent`) al submit.  
  * Precompila automaticamente il campo insegnante tramite `inject('userId')`.

###  **`PersonalArea.vue`**

* **Contenuto reale**:  
  * Recupera i dati dell'utente autenticato dal backend (`seePersonalData`).  
  * Visualizza il nome utente e le ripetizioni relative.  
  * Implementa `onMounted()` per caricare i dati alla vista.  
* **Funzionalità**:  
  * Visualizza info personali (nome, ruolo, email).  
  * Permette il logout.  
* **Componenti usati**:  
  * `SeePersonalRipetitions.vue`: lista delle ripetizioni personali.

## **TODOs Aggiornati al 26/05/2025**

✅ Login automatico nella stessa sessione  
✅ Sistema di creazione e prenotazione ripetizioni  
⏳ Sistema di feedback e recensioni  
⬜ Integrazione del chatbot di assistenza  
⬜ Rifinitura estetica e UI avanzata  
⬜ Miglioramento UX nella gestione prenotazioni e calendario  
🟥 Completamento App Mobile (molto probabilmente non verra’ implementata)

