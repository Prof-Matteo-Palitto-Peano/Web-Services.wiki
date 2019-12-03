# Hyper Text Transfer Protocol
Un **Protocollo** e' un insieme di regole che hanno uno scopo comune, in questo caso lo scopo e' il trasferimento di informazione tra 2 computer.

HTTP e' un protocollo a **livello applicativo** che usa le reti informatiche per il **trasporto** e in particolare usa il protocollo **TCP/IP** che ne garantisce l'integrita' dell'informazione.

**Hyper Text** tradotto in Italiano **Ipertesto** è un insieme di documenti messi in relazione tra loro per mezzo di parole chiave. Può essere visto come una rete o **ragnatela (WEB)** ; i documenti ne costituiscono i nodi. La caratteristica principale di un ipertesto è che la lettura può svolgersi in maniera non lineare: qualsiasi documento della rete può essere "il successivo", in base alla scelta del lettore di quale parola chiave usare come collegamento.

Le parole **chiave** sono messe in evidenza e quando cliccate il **client(Navigatore|Browser)** usato per la lettura del documento **Naviga (Browse)** al nuovo documento associato a quella parola chiave **(Link)**.

## HTTP is MEDIA independent
Qualsisi sia il tipo di dato (testo, musica, video...) puo' essere trasferito tra i due computer a patto che entrambi lo possano gestire.

## HTTP is CONNECTION-LESS 
La connessione avviene tra un Client e un server **(Web Client <-HTTP-> Web Server)**

Il Client viene chiamato **WEB Browser**, ovvero **Navigatore della ragnatela**, si connette al **WEB Server** mediante connessione TCP/IP e richiede un documento. Il Browser rimarra' quindi in attesa di risposta.

Il **WEB Server** riceve la richiesta, la elabora, e invia la **risposta** al WEB Browser.

Una volta ricevuta la risposta, il Browser interrompe la connessione TCP/IP.

Se il Browser volesse richiedere una nuova pagina al server, dovrebbe re-iniziare una nuova connessione TCP/IP.

Propio per questa caratteristica che la connessione TCP/IP viene creata e distrutta per il trasferimento di ogni documento, il protocollo HTTP viene detto CONNECTION-LESS.

## HTTP is STATE-LESS
Entrambi il Client che il Server non mantengono alcuna informazione della connessione tra loro avvenuta, e quindi se ci fosse una ulteriore connessione tra i due, sarebbe come se fosse la prima volta...