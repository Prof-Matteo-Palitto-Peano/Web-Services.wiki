# Che cos'e' un Servlet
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

# Servlet Application Programming Interface (API)
Sono l'insieme delle classi e interfaccie che permettono al nostro programma Java (Servlet) di comunicare con il Web Server.

## javax.servlet Package
Contiene quelle Classi e Interfaccie che permettono al Web/Servlet Container di gestire i Servlet, come per esempio inizializzare, eseguire e fermare l'esecuzione del Servlet.

Questi sono generali e non specifici al protocollo HTTP.

#### Methods of Servlet interface
<table class="alt">
<tbody><tr><th>Method</th><th>Description</th></tr>
<tr><td><strong>public void init(ServletConfig config)</strong></td><td> inizzializza il servlet. Viene invocato dal Servlet/Web Container una sola volta.</td></tr>
<tr><td><strong>public void service(ServletRequest request,ServletResponse response)</strong></td><td> Viene invocato dal Web Container tutte le volte il Web Server riceve una richiesta ed e' usato per elaborare la richiesta e quindi fornire la risposta.</td></tr>
<tr><td><strong>public void destroy()</strong></td><td> Viene invocato dal Web Container una sola volta quando il Servlet sta per essere eliminato</td></tr>
<tr><td><strong>public ServletConfig getServletConfig()</strong></td><td> restituisce L'Oggetto **ServletConfig**.</td></tr>
<tr><td><strong>public String getServletInfo()</strong></td><td> restituisce informazioni relative al servlet come chi e' l'autore, copyright, versione etc.</td></tr>

</tbody></table>

#### Esempio di Servlet
```java
import java.io.*;  
import javax.servlet.*;  
  
public class First implements Servlet{  
ServletConfig config=null;  
  
public void init(ServletConfig config){  
this.config=config;  
System.out.println("servlet is initialized");  
}  
  
public void service(ServletRequest req,ServletResponse res)  
throws IOException,ServletException{  
  
res.setContentType("text/html");  
  
PrintWriter out=res.getWriter();  
out.print("<html><body>");  
out.print("<b>hello simple servlet</b>");  
out.print("</body></html>");  
  
}  
public void destroy(){System.out.println("servlet is destroyed");}  
public ServletConfig getServletConfig(){return config;}  
public String getServletInfo(){return "copyright 2007-1010";}  
  
}  
```
## javax.servlet.http Package
Contiene quelle Classi e Interfaccie per ricevere una Richiesta e inviare una risposta con il Protocollo HTTP.