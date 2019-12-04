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
<tr><td><strong>public ServletConfig getServletConfig()</strong></td><td> restituisce L'Oggetto <b>ServletConfig</b>.</td></tr>
<tr><td><strong>public String getServletInfo()</strong></td><td> restituisce informazioni relative al servlet come chi e' l'autore, copyright, versione etc.</td></tr>

</tbody></table>

#### Esempio di Servlet che implementa l'interfaccia Servlet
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
### GenericServlett Class
Serve per fornire al programmatore una implementazione di **default** per l'implementazione di un Servlet.

**GenericServlett** class implementa tutti i metodi delle interfaccie **Servlet**, **ServletConfig** e **Serializable** tranne del Metodo **service**.

Questa e' la lista dei metodi implementati dalla classe:

<ol class="points">
<li><strong>public void init(ServletConfig config)</strong> initializza il servlet.</li>
<li><strong>public abstract void service(ServletRequest request, ServletResponse response)</strong> Viene invocato dal Web Container tutte le volte il Web Server riceve una richiesta ed e' usato per elaborare la richiesta e quindi fornire la risposta. Questo Metodo e' <b>ASTRATTO</b> e dovra' essere implementato dalla classe che eredita la classe <b>GenericServlett</b></li>
<li><strong>public void destroy()</strong> Viene invocato dal Web Container una sola volta quando il Servlet sta per essere eliminato.</li>
<li><strong>public ServletConfig getServletConfig()</strong> restituisce L'Oggetto <b>ServletConfig</b>.</li>
<li><strong>public String getServletInfo()</strong> restituisce informazioni relative al servlet come chi e' l'autore, copyright, versione etc.</li>
<li><strong>public void init()</strong> risparmia al programmatore di dover chiamare <b>super.init(config)</b>. </li>
<li><strong>public ServletContext getServletContext()</strong> restituisce L'Oggetto <b>ServletContext</b>. </li>
<li><strong>public String getInitParameter(String name)</strong> restituisce il valore del parametero di nome "name" passato al Metodo. </li>
<li><strong>public Enumeration getInitParameterNames()</strong> restituisce tutti i parameteri definiti nel file web.xml. </li>
<li><strong>public String getServletName()</strong> restituisce il nome dell'Oggetto servlet. </li>
<li><strong>public void log(String msg)</strong>  scrive il messaggio nel file log del servlet.</li>
<li><strong>public void log(String msg,Throwable t)</strong> scrive il messaggio di spiegazione  nel file log del servlet insieme allo stack trace. </li>
</ol>

#### Esempio di Servlet che eredita la classe GenericServlet
```java
import java.io.*;  
import javax.servlet.*;  
  
public class First extends GenericServlet{  
public void service(ServletRequest req,ServletResponse res)  
throws IOException,ServletException{  
  
res.setContentType("text/html");  
  
PrintWriter out=res.getWriter();  
out.print("<html><body>");  
out.print("<b>hello generic servlet</b>");  
out.print("</body></html>");  
  
}  
}  
```

## javax.servlet.http Package
Contiene quelle Classi e Interfaccie per ricevere una Richiesta e inviare una risposta con il Protocollo HTTP.