# Che cos'è MVC?
**MVC** è una suddivisione logica del codice che separa la logica del programma, la presentazione dei dati all'utente e la struttura dati. In **MVC**,
* **M** sta per **Modello** (struttura dati)
* **V** sta per **View** (Presentazione)
* **C** sta per **controller** (logica del programma)

**MVC** è un modo sistematico di utilizzare l'applicazione in cui il flusso inizia dal livello **VIEW**, in cui la richiesta viene effettuata, per poi essere elaborata nel livello **CONTROLLER**(logica), e inviata al livello **MODEL** per memorizzare i dati e viceversa (i dati contenuti nel MODEL vengono prelevati dal CONTROLLER e inviati al VIEW).

## Model Layer
Questo è il blocco di codice che si occupa di gestire i dati.
* È costituito da tutti i dati dell'applicazione (permanenti e non)
* Rappresenta anche lo stato dell'applicazione
* È costituito da classi che hanno la connessione anche all'eventuale database
* Il **Model** fornisce i dati al **Controller**, quando richiesti
* Il **Model** aggiorna la struttura dati quando richiesto dal **Controller**

## View Layer
Responsabile dell'interfaccia utente dell'applicazione.

* Si occupa di formattare e rendere efficace la comunicazione dei dati all'utente. 
* Eventualmente richiede l'inserimento di dati.

Nel caso si parli di **Servlet** e tecnologie **WEB**, esso consiste in **HTML**, **JSP**, e **Javascript**.

Viene utilizzato per visualizzare i dati recuperati dal **controller** che a loro volta recupera i dati dalle classi del **Model** layer.

## Controller Layer
Funziona come un "man in the middle" tra View e Model.
* Intercetta tutte le richieste che provengono dal **View Layer**.
* Esegue la convalida della richiesta e Elabora i dati.
* Accede al **Model Layer** per memorizzare eventuali dati e/o per richiedere dati per soddisfare la richiesta ricevuta.
* Finalmente inoltra la risposta al **Model View** per la visualizzazione della risposta.

![image](https://user-images.githubusercontent.com/56297329/77945284-b2f66180-72c0-11ea-8449-9a2f880ce6a3.png)

## Vantaggi del modello MVC
* Facile da mantenere
* Facile da estendere
* Facile da testare

# Esempio di architettura MVC
Un semplice esempio per la realizzazione di un modulo di autenticazione.

![image](https://user-images.githubusercontent.com/56297329/77947016-8b54c880-72c3-11ea-964e-5b5e62cf4e3a.png)
![image](https://user-images.githubusercontent.com/56297329/77947051-97d92100-72c3-11ea-97f8-b318e09bf09a.png)

 
Il modulo, generato dal **View Layer** ,ha due variabili "email" e "password".

Una volta che l'utente inserisce e-mail e password e fa clic su Invia, l'azione/richiesta viene passata al mvc_servlet dove i valori inseriti per e-mail e password vengono ricevuti sotto forma di parametri.

Questo mvc_servlet costituisce il **controller**. 

Qui in mvc_servlet la richiesta viene inviata all'oggetto bean che funge da **Model layer**. I valori di e-mail e password vengono quindi memorizzati per ulteriore uso.

Il controller richiede quindi il valore dell'email e viene inviata al **View Layer** per generare la schermata di benvenuto.

