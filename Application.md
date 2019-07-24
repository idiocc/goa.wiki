The application is the instance created by the Goa class. It can provide the callback listener via the `callback` method, as well as start listening for connections itself. _Application_ extends the _EventEmitter_ class, so it's possible to listen on events, e.g.,

```js
app.on('error', (err) => {
  // handle error
})
```

<strong><a name="type-_goaapplication">`_goa.Application`</a> extends <a title="All EventEmitters emit the event 'newListener' when new listeners are added and 'removeListener' when existing listeners are removed." href="https://nodejs.org/api/events.html#events_class_eventemitter">`events.EventEmitter`</a></strong>: The application interface.
<table>
 <thead><tr>
  <th>Name</th>
  <th>Type &amp; Description</th>
 </tr></thead>
 <tr>
  <td rowSpan="3" align="center">proxy</td>
  <td><em>boolean</em></td>
  <td rowSpan="3">-</td>
 </tr>
 <tr></tr>
 <tr>
  <td>Whether the server is running behind a proxy.</td>
 </tr>
 <tr>
  <td rowSpan="3" align="center"><strong>middleware*</strong></td>
  <td><em>!Array&lt;<a href="#type-<em>goamiddleware" title="The function to handle requests which can be installed with the <code>.use</code> method.">!</em>goa.Middleware</a>&gt;</em></td>
  <td rowSpan="3">-</td>
 </tr>
 <tr></tr>
 <tr>
  <td>The array with middleware used on the server.</td>
 </tr>
 <tr>
  <td rowSpan="3" align="center"><strong>context*</strong></td>
  <td><em><a href="Context#type-<em>goacontext" title="<should be dynamic> The context object.">!</em>goa.Context</a></em></td>
  <td rowSpan="3">-</td>
 </tr>
 <tr></tr>
 <tr>
  <td>The context object for each request.</td>
 </tr>
 <tr>
  <td rowSpan="3" align="center"><strong>request*</strong></td>
  <td><em><a href="Request#type-<em>goarequest" title="<should be dynamic> The request object.">!</em>goa.Request</a></em></td>
  <td rowSpan="3">-</td>
 </tr>
 <tr></tr>
 <tr>
  <td>The request object for each request.</td>
 </tr>
 <tr>
  <td rowSpan="3" align="center"><strong>response*</strong></td>
  <td><em><a href="Response#type-<em>goaresponse" title="<should be dynamic> The response object.">!</em>goa.Response</a></em></td>
  <td rowSpan="3">-</td>
 </tr>
 <tr></tr>
 <tr>
  <td>The response object for each request.</td>
 </tr>
 <tr>
  <td rowSpan="3" align="center">env</td>
  <td><em>string</em></td>
  <td rowSpan="3">`development`</td>
 </tr>
 <tr></tr>
 <tr>
  <td>The value from the <code>NODE_ENV</code> environment variable.</td>
 </tr>
 <tr>
  <td rowSpan="3" align="center">keys</td>
  <td><em>!(<a href="https://github.com/idiocc/cookies/wiki/Keygrip#type-<em>goakeygrip" title="Keygrip is a tool to encrypt sessions using a set of keys"></em>goa.Keygrip</a> | Array&lt;string&gt;)</em></td>
  <td rowSpan="3">-</td>
 </tr>
 <tr></tr>
 <tr>
  <td>The keys for signing of the cookies.</td>
 </tr>
 <tr>
  <td rowSpan="3" align="center">silent</td>
  <td><em>boolean</em></td>
  <td rowSpan="3">`false`</td>
 </tr>
 <tr></tr>
 <tr>
  <td>Whether to not log an error when it happens.</td>
 </tr>
 <tr>
  <td rowSpan="3" align="center"><strong>listen*</strong></td>
  <td><em>function()</em></td>
  <td rowSpan="3">-</td>
 </tr>
 <tr></tr>
 <tr>
  <td>Shorthand for: <code>http.createServer(app.callback()).listen(...)</code></td>
 </tr>
 <tr>
  <td rowSpan="3" align="center"><strong>use*</strong></td>
  <td><em>function(<a href="#type-<em>goamiddleware" title="The function to handle requests which can be installed with the <code>.use</code> method.">!</em>goa.Middleware</a>): <a href="#type-<em>goaapplication" title="The application interface.">!</em>goa.Application</a></em></td>
  <td rowSpan="3">-</td>
 </tr>
 <tr></tr>
 <tr>
  <td>Use the given middleware <code>fn</code>. Old-style middleware will be converted.</td>
 </tr>
 <tr>
  <td rowSpan="3" align="center"><strong>callback*</strong></td>
  <td><em>function(): function(<a href="https://nodejs.org/api/http.html#http<em>class</em>http<em>incomingmessage" title="The first argument to the 'request' event.">!http.IncomingMessage</a>, <a href="https://nodejs.org/api/http.html#http</em>response_socket" title="The second parameter to the 'request' event.">!http.ServerResponse</a>)</em></td>
  <td rowSpan="3">-</td>
 </tr>
 <tr></tr>
 <tr>
  <td>Returns the request handler callback for node's native http/http2 server composed of the installed middleware.</td>
 </tr>
 <tr>
  <td rowSpan="3" align="center"><strong>createContext*</strong></td>
  <td><em>function(<a href="https://nodejs.org/api/http.html#http<em>class</em>http<em>incomingmessage" title="The first argument to the 'request' event.">!http.IncomingMessage</a>, <a href="https://nodejs.org/api/http.html#http</em>response_socket" title="The second parameter to the 'request' event.">!http.ServerResponse</a>)</em></td>
  <td rowSpan="3">-</td>
 </tr>
 <tr></tr>
 <tr>
  <td><code>＠private</code> Initialize a new context.</td>
 </tr>
 <tr>
  <td rowSpan="3" align="center"><strong>onerror*</strong></td>
  <td><em>function(!Error)</em></td>
  <td rowSpan="3">-</td>
 </tr>
 <tr></tr>
 <tr>
  <td><code>＠private</code> Default error handler.</td>
 </tr>
 <tr>
  <td rowSpan="3" align="center">subdomainOffset</td>
  <td><em>number</em></td>
  <td rowSpan="3">-</td>
 </tr>
 <tr></tr>
 <tr>
  <td>For example, if the domain is "tobi.ferrets.example.com": If <code>app.subdomainOffset</code> is not set, request.subdomains is <code>["ferrets", "tobi"]</code>. If <code>app.subdomainOffset</code> is 3, request.subdomains is <code>["tobi"]</code>.</td>
 </tr>
</table>




