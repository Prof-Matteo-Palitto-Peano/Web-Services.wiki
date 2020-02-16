# Java Server Page 
Una pagina JSP è costituita da markup (X)HTML frammentato da sezioni di codice Java.

Il codice Java e' inserito nella pagina HTML delimitandolo da appositi TAGs:

## Dichiarazione
```
<%! codice %>
```
possono essere utilizzate sia per le variabili che per metodi.

## Scriptlet
```
<% codice %>
```
Dove codice in questo caso puo' essere qualsiasi istruzione Java.

Esempio:
```jsp
<div class="w3-card-4">
    <% if ( sex.equals("lui") ) { %>
  <header class="w3-container w3-blue">
          <% } else { %>
  <header class="w3-container w3-pink">
          <% } %>
    <div id="userList" style="white-space: nowrap"> <h4>User List: </h4> </div>
  </header>
```
## Espressioni
```
<%= espressione java%>
```
L'espressione verra' valutata e il risultato convertito in stringa e inserito nella pagina HTML
```jsp
<h2> connesso con il server all'indirizzo IP: <%= request.getRemoteHost() %></h2>
```
NOTA: L'uso nell'espressione precedente della variabile implicita **request**

### Variabili Implicite
JSP mette a disposizione degli sviluppatori in ogni pagina delle variabili che possono essere usate senza essere esplicitamente dichiarate.

<table class="table table-bordered">
<tbody><tr>
<th style="width:11%">S.No.</th>
<th style="text-align:center;">Object &amp; Description</th>
</tr>
<tr>
<td style="text-align:center;vertical-align:middle;">1</td>
<td><p><b>request</b></p>
<p>This is the <b>HttpServletRequest</b> object associated with the request.</p>
</td>
</tr>
<tr>
<td style="text-align:center;vertical-align:middle;">2</td>
<td><p><b>response</b></p>
<p>This is the <b>HttpServletResponse</b> object associated with the response to the client.</p>
</td>
</tr>
<tr>
<td style="text-align:center;vertical-align:middle;">3</td>
<td><p><b>out</b></p>
<p>This is the <b>PrintWriter</b> object used to send output to the client.</p>
</td>
</tr>
<tr>
<td style="text-align:center;vertical-align:middle;">4</td>
<td><p><b>session</b></p>
<p>This is the <b>HttpSession</b> object associated with the request.</p>
</td>
</tr>
<tr>
<td style="text-align:center;vertical-align:middle;">5</td>
<td><p><b>application</b></p>
<p>This is the <b>ServletContext</b> object associated with the application context.</p>
</td>
</tr>
<tr>
<td style="text-align:center;vertical-align:middle;">6</td>
<td><p><b>config</b></p>
<p>This is the <b>ServletConfig</b> object associated with the page.</p>
</td>
</tr>
<tr>
<td style="text-align:center;vertical-align:middle;">7
</td><td><p><b>pageContext</b></p>
<p>This encapsulates use of server-specific features like higher performance <b>JspWriters</b>.</p>
</td>
</tr>
<tr>
<td style="text-align:center;vertical-align:middle;">8</td>
<td><p><b>page</b></p>
<p>This is simply a synonym for <b>this</b>, and is used to call the methods defined by the translated servlet class.</p>
</td>
</tr>
<tr>
<td style="text-align:center;vertical-align:middle;">9</td>
<td><p><b>Exception</b></p>
<p>The <b>Exception</b> object allows the exception data to be accessed by designated JSP.</p>
</td>
</tr>
</tbody></table>

Per ognuno di questi oggetti sono associati dei metodi, per esempio consideriamo l'oggetto **request**

<table class="table table-bordered">
<tbody><tr>
<th style="width:11%">S.No.</th>
<th style="text-align:center;">Method &amp; Description</th>
</tr>
<tr>
<td style="text-align:center;vertical-align:middle;">1</td>
<td><p><b>Cookie[] getCookies()</b></p>
<p>Returns an array containing all of the Cookie objects the client sent with this request.</p>
</td>
</tr>
<tr>
<td style="text-align:center;vertical-align:middle;">2</td>
<td><p><b>Enumeration getAttributeNames()</b></p>
<p>Returns an Enumeration containing the names of the attributes available to this request.</p>
</td>
</tr>
<tr>
<td style="text-align:center;vertical-align:middle;">3</td>
<td><p><b>Enumeration getHeaderNames()</b></p>
<p>Returns an enumeration of all the header names this request contains.</p>
</td>
</tr>
<tr>
<td style="text-align:center;vertical-align:middle;">4</td>
<td><p><b>Enumeration getParameterNames()</b></p>
<p>Returns an enumeration of String objects containing the names of the parameters contained in this request.</p>
</td>
</tr>
<tr>
<td style="text-align:center;vertical-align:middle;">5</td>
<td><p><b>HttpSession getSession()</b></p>
<p>Returns the current session associated with the this request, or if the request does not have a session, creates one.</p>
</td>
</tr>
<tr>
<td style="text-align:center;vertical-align:middle;">6</td>
<td><p><b>HttpSession getSession(boolean create)</b></p>
<p>Returns the current HttpSession associated with the this request or, if if there is no current session and create is true, returns a new session.</p>
</td>
</tr>
<tr>
<td style="text-align:center;vertical-align:middle;">7</td>
<td><p><b>Locale getLocale()</b></p>
<p>Returns the preferred Locale that the client will accept content in, based on the Accept-Language header.</p>
</td>
</tr>
<tr>
<td style="text-align:center;vertical-align:middle;">8</td>
<td><p><b>Object getAttribute(String name)</b></p>
<p>Returns the value of the named attribute as an Object, or null if no attribute of the given name exists.</p>
</td>
</tr>
<tr>
<td style="text-align:center;vertical-align:middle;">9</td>
<td><p><b>ServletInputStream getInputStream()</b></p>
<p>Retrieves the body of the request as binary data using a ServletInputStream.</p>
</td>
</tr>
<tr>
<td style="text-align:center;vertical-align:middle;">10</td>
<td><p><b>String getAuthType()</b></p>
<p>Returns the name of the authentication scheme used to protect the servlet, for example, "BASIC" or "SSL," or null if the JSP was not protected.</p>
</td>
</tr>
<tr>
<td style="text-align:center;vertical-align:middle;">11</td>
<td><p><b>String getCharacterEncoding()</b></p>
<p>Returns the name of the character encoding used in the body of this request.</p>
</td>
</tr>
<tr>
<td style="text-align:center;vertical-align:middle;">12</td>
<td><p><b>String getContentType()</b></p>
<p>Returns the MIME type of the body of the request, or null if the type is not known.</p>
</td>
</tr>
<tr>
<td style="text-align:center;vertical-align:middle;">13</td>
<td><p><b>String getContextPath()</b></p>
<p>Returns the portion of the request URI that indicates the context of the request.</p>
</td>
</tr>
<tr>
<td style="text-align:center;vertical-align:middle;">14</td>
<td><p><b>String getHeader(String name)</b></p>
<p>Returns the value of the specified request header as a String.</p>
</td>
</tr>
<tr>
<td style="text-align:center;vertical-align:middle;">15</td>
<td><p><b>String getMethod()</b></p>
<p>Returns the name of the HTTP method with which this request was made, for example, GET, POST, or PUT.</p>
</td>
</tr>
<tr>
<td style="text-align:center;vertical-align:middle;">16</td>
<td><p><b>String getParameter(String name)</b></p>
<p style="background-color: orange;">Returns the value of a request parameter as a String, or null if the parameter does not exist.</p>
</td>
</tr>
<tr>
<td style="text-align:center;vertical-align:middle;">17</td>
<td><p><b>String getPathInfo()</b></p>
<p>Returns any extra path information associated with the URL the client sent when it made this request.</p>
</td>
</tr>
<tr>
<td style="text-align:center;vertical-align:middle;">18</td>
<td><p><b>String getProtocol()</b></p>
<p>Returns the name and version of the protocol the request uses.</p>
</td>
</tr>
<tr>
<td style="text-align:center;vertical-align:middle;">19</td>
<td><p><b>String getQueryString()</b></p>
<p>Returns the query string that is contained in the request URL after the path.</p>
</td>
</tr>
<tr>
<td style="text-align:center;vertical-align:middle;">20</td>
<td><p><b>String getRemoteAddr()</b></p>
<p>Returns the Internet Protocol (IP) address of the client that sent the request.</p>
</td>
</tr>
<tr>
<td style="text-align:center;vertical-align:middle;">21</td>
<td><p><b>String getRemoteHost()</b></p>
<p>Returns the fully qualified name of the client that sent the request.</p>
</td>
</tr>
<tr>
<td style="text-align:center;vertical-align:middle;">22</td>
<td><p><b>String getRemoteUser()</b></p>
<p>Returns the login of the user making this request, if the user has been authenticated, or null if the user has not been authenticated.</p>
</td>
</tr>
<tr>
<td style="text-align:center;vertical-align:middle;">23</td>
<td><p><b>String getRequestURI()</b></p>
<p>Returns the part of this request's URL from the protocol name up to the query string in the first line of the HTTP request.</p>
</td>
</tr>
<tr>
<td style="text-align:center;vertical-align:middle;">24</td>
<td><p><b>String getRequestedSessionId()</b></p>
<p>Returns the session ID specified by the client.</p>
</td>
</tr>
<tr>
<td style="text-align:center;vertical-align:middle;">25</td>
<td><p><b>String getServletPath()</b></p>
<p>Returns the part of this request's URL that calls the JSP.</p>
</td>
</tr>
<tr>
<td style="text-align:center;vertical-align:middle;">26</td>
<td><p><b>String[] getParameterValues(String name)</b></p>
<p>Returns an array of String objects containing all of the values the given request parameter has, or null if the parameter does not exist.</p>
</td>
</tr>
<tr>
<td style="text-align:center;vertical-align:middle;">27</td>
<td><p><b>boolean isSecure()</b></p>
<p>Returns a boolean indicating whether this request was made using a secure channel, such as HTTPS.</p>
</td>
</tr>
<tr>
<td style="text-align:center;vertical-align:middle;">28</td>
<td><p><b>int getContentLength()</b></p>
<p>Returns the length, in bytes, of the request body and made available by the input stream, or -1 if the length is not known.</p>
</td>
</tr>
<tr>
<td style="text-align:center;vertical-align:middle;">29</td>
<td><p><b>int getIntHeader(String name)</b></p>
<p>Returns the value of the specified request header as an int.</p>
</td>
</tr>
<tr>
<td style="text-align:center;vertical-align:middle;">30</td>
<td><p><b>int getServerPort()</b></p>
<p>Returns the port number on which this request was received.</p>
</td>
</tr>
</tbody></table>