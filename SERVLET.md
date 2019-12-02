## Che cos'e' un Servlet
Il Servlet e' un programma scritto con il linguaggio di programmazione Java e che usa delle **estensioni** per poter dialogare con il Servlet-Container di un Web-Server.

Il Servlet viene **inizializzato**, **avviato**, e eventualmente **stoppato** dal Web-Server tramite il Web-Container.

Una volta **avviato**, il servlet riceve le richieste inoltrate dai Client(Browser) al Web-Server, tramite il Servlet-Container, quindi ne **elabora** la risposta e la fornisce al Web-Server che a sua volta la inoltra al Client.

![Servlet,  Servlet-Container, Web-Server, Client](https://www.w3processing.com/Servlet/images/sequence.png)

## Sviluppo di Servlet in Netbeans
### Installare le estensioni
Per poter sviluppare dei Servlet usando Netbeans IDE, e' necessario installare installare il **Java EE Base** Plugin.

Una volta installto il Plugin si avra' la possibilita' di creare un nuovo progetto di tipo **Java Web**.
### Installare il Web Server
Per poter avviare un Servlet sara' necessario aggiungere un nuovo **Server** dal TAB **Services** di Netbeans.

Per esempio potremmo usare **Tomcat** oppure **GlassFish**.