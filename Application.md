The application is the instance created by the Goa class. It can provide the callback listener via the `callback` method, as well as start listening for connections itself. _Application_ extends the _EventEmitter_ class, so it's possible to listen on events, e.g.,

```js
app.on('error', (err) => {
  // handle error
})
```

<strong><a name="type-application">`Application`</a> extends <a href="https://nodejs.org/api/events.html#events_class_eventemitter" title="Emits named events that cause listeners to be called."><code><img src=".documentary/type-icons/node.png" alt="Node.JS Docs">events.EventEmitter</code></a></strong>: The application interface.
<table>
 <thead><tr>
  <th>Name</th>
  <th>Type &amp; Description</th>
  <th>Initial</th>
 </tr></thead>
 <tr>
  <td rowSpan="3" align="center"><ins>constructor</ins></td>
  <td colSpan="2"><em>new (options?: <a href="#type-applicationoptions" title="Options for the application constructor.">ApplicationOptions</a>) => <a href="#type-application" title="The application interface.">Application</a></em></td>
 </tr>
 <tr></tr>
 <tr>
  <td colSpan="2">
   Creates a new app instance.
  </td>
 </tr>
 <tr>
  <td rowSpan="3" align="center"><ins>proxy</ins></td>
  <td><em>boolean</em></td>
  <td rowSpan="3"><code>false</code></td>
 </tr>
 <tr></tr>
 <tr>
  <td>
   Whether the server is running behind a proxy.
  </td>
 </tr>
 <tr>
  <td rowSpan="3" align="center"><ins>middleware</ins></td>
  <td><em>!Array&lt;<a href="#middlewarectx-contextnext-function-promisevoid" title="The function to handle requests which can be installed with the `.use` method.">!Middleware</a>&gt;</em></td>
  <td rowSpan="3"><code>[]</code></td>
 </tr>
 <tr></tr>
 <tr>
  <td>
   The array with middleware used on the server.
  </td>
 </tr>
 <tr>
  <td rowSpan="3" align="center"><ins>context</ins></td>
  <td><em><a href="Context#type-context" title="The context object for each request.">!Context</a></em></td>
  <td rowSpan="3">-</td>
 </tr>
 <tr></tr>
 <tr>
  <td>
   The context object for each request.
  </td>
 </tr>
 <tr>
  <td rowSpan="3" align="center"><ins>request</ins></td>
  <td><em><a href="Request#type-request" title="The request object.">!Request</a></em></td>
  <td rowSpan="3">-</td>
 </tr>
 <tr></tr>
 <tr>
  <td>
   The request object for each request.
  </td>
 </tr>
 <tr>
  <td rowSpan="3" align="center"><ins>response</ins></td>
  <td><em><a href="Response#type-response" title="The response object.">!Response</a></em></td>
  <td rowSpan="3">-</td>
 </tr>
 <tr></tr>
 <tr>
  <td>
   The response object for each request.
  </td>
 </tr>
 <tr>
  <td rowSpan="3" align="center"><ins>env</ins></td>
  <td><em>string</em></td>
  <td rowSpan="3"><code>development</code></td>
 </tr>
 <tr></tr>
 <tr>
  <td>
   The value from the <code>NODE_ENV</code> environment variable.
  </td>
 </tr>
 <tr>
  <td rowSpan="3" align="center"><ins>keys</ins></td>
  <td><em>!(<a href="https://github.com/idiocc/cookies/wiki/Keygrip#type-keygrip" title="Signing and verifying data (such as cookies or URLs) through a rotating credential system.">Keygrip</a> | Array&lt;string&gt;)</em></td>
  <td rowSpan="3">-</td>
 </tr>
 <tr></tr>
 <tr>
  <td>
   The keys for signing of the cookies.
  </td>
 </tr>
 <tr>
  <td rowSpan="3" align="center"><ins>silent</ins></td>
  <td><em>boolean</em></td>
  <td rowSpan="3"><code>false</code></td>
 </tr>
 <tr></tr>
 <tr>
  <td>
   Whether to not log an error when it happens.
  </td>
 </tr>
 <tr>
  <td rowSpan="3" align="center"><ins>subdomainOffset</ins></td>
  <td><em>number</em></td>
  <td rowSpan="3"><code>2</code></td>
 </tr>
 <tr></tr>
 <tr>
  <td>
   For example, if the domain is <em>tobi.ferrets.example.com</em>:
   <li>if <code>app.subdomainOffset</code> is not set, request.subdomains is <code>["ferrets", "tobi"]</code>.</li>
   <li>if <code>app.subdomainOffset</code> is 3, request.subdomains is <code>["tobi"]</code>.</li>
  </td>
 </tr>
 <tr>
  <td rowSpan="3" align="center"><ins>listen</ins></td>
  <td colSpan="2"><em>(...args: *[]) => <a href="https://nodejs.org/api/http.html#http_class_http_server" title="An HTTP server that extends net.Server to handle network requests."><img src=".documentary/type-icons/node-odd.png" alt="Node.JS Docs">!http.Server</a></em></td>
 </tr>
 <tr></tr>
 <tr>
  <td colSpan="2">
   Shorthand for: <code>http.createServer(app.callback()).listen(...)</code>.
  </td>
 </tr>
 <tr>
  <td rowSpan="3" align="center"><ins>use</ins></td>
  <td colSpan="2"><em>(middleware: <a href="#middlewarectx-contextnext-function-promisevoid" title="The function to handle requests which can be installed with the `.use` method.">!Middleware</a>) => <a href="#type-application" title="The application interface.">!Application</a></em></td>
 </tr>
 <tr></tr>
 <tr>
  <td colSpan="2">
   Use the given middleware <code>fn</code>. Old-style middleware will be converted.
  </td>
 </tr>
 <tr>
  <td rowSpan="3" align="center"><ins>callback</ins></td>
  <td colSpan="2"><em>() => function(<a href="https://nodejs.org/api/http.html#http_class_http_incomingmessage" title="A readable stream that receives data from the client in chunks. The first argument of the http.Server.on(&quot;request&quot;) event."><img src=".documentary/type-icons/node-odd.png" alt="Node.JS Docs">!http.IncomingMessage</a>, <a href="https://nodejs.org/api/http.html#http_class_http_serverresponse" title="A writable stream that communicates data to the client. The second argument of the http.Server.on(&quot;request&quot;) event."><img src=".documentary/type-icons/node-odd.png" alt="Node.JS Docs">!http.ServerResponse</a>)</em></td>
 </tr>
 <tr></tr>
 <tr>
  <td colSpan="2">
   Returns the request handler callback for Node's native <em>http/http2</em> server composed of the installed middleware.
  </td>
 </tr>
 <tr>
  <td rowSpan="3" align="center"><ins>createContext</ins></td>
  <td colSpan="2"><em>(req: <a href="https://nodejs.org/api/http.html#http_class_http_incomingmessage" title="A readable stream that receives data from the client in chunks. The first argument of the http.Server.on(&quot;request&quot;) event."><img src=".documentary/type-icons/node-even.png" alt="Node.JS Docs">!http.IncomingMessage</a>, res: <a href="https://nodejs.org/api/http.html#http_class_http_serverresponse" title="A writable stream that communicates data to the client. The second argument of the http.Server.on(&quot;request&quot;) event."><img src=".documentary/type-icons/node-even.png" alt="Node.JS Docs">!http.ServerResponse</a>) => <a href="Context#type-context" title="The context object for each request.">!Context</a></em></td>
 </tr>
 <tr></tr>
 <tr>
  <td colSpan="2">
   <code>＠private</code> Initialize a new context.
  </td>
 </tr>
 <tr>
  <td rowSpan="3" align="center"><ins>onerror</ins></td>
  <td colSpan="2"><em>(error: !Error) => ?</em></td>
 </tr>
 <tr></tr>
 <tr>
  <td colSpan="2">
   <code>＠private</code> Default error handler.
  </td>
 </tr>
 <tr>
  <td rowSpan="3" align="center"><ins>toJSON</ins></td>
  <td colSpan="2"><em>() => !Object</em></td>
 </tr>
 <tr></tr>
 <tr>
  <td colSpan="2">
   Return JSON representation.
  </td>
 </tr>
 <tr>
  <td rowSpan="3" align="center"><ins>inspect</ins></td>
  <td colSpan="2"><em>() => !Object</em></td>
 </tr>
 <tr></tr>
 <tr>
  <td colSpan="2">
   <code>util.inspect()</code> implementation, which just returns the JSON output.
  </td>
 </tr>
</table>


<details>
 <summary><strong><a name="type-applicationoptions"><code>ApplicationOptions</code></a></strong>: Options for the application constructor.</summary>
<table>
 <thead><tr>
  <th>Name</th>
  <th>Type &amp; Description</th>
  <th>Default</th>
 </tr></thead>
 <tr>
  <td rowSpan="3" align="center">proxy</td>
  <td><em>boolean</em></td>
  <td rowSpan="3"><code>false</code></td>
 </tr>
 <tr></tr>
 <tr>
  <td>
   Whether the app should start in a proxy mode.
  </td>
 </tr>
 <tr>
  <td rowSpan="3" align="center">subdomainOffset</td>
  <td><em>number</em></td>
  <td rowSpan="3"><code>2</code></td>
 </tr>
 <tr></tr>
 <tr>
  <td>
   The offset for subdomains.
  </td>
 </tr>
 <tr>
  <td rowSpan="3" align="center">env</td>
  <td><em>string</em></td>
  <td rowSpan="3">-</td>
 </tr>
 <tr></tr>
 <tr>
  <td>
   App environment. The default is <code>process.env.NODE_ENV || 'development'</code>.
  </td>
 </tr>
 <tr>
  <td rowSpan="3" align="center">keys</td>
  <td><em>!(<a href="https://github.com/idiocc/cookies/wiki/Keygrip#type-keygrip" title="Signing and verifying data (such as cookies or URLs) through a rotating credential system.">Keygrip</a> | Array&lt;string&gt;)</em></td>
  <td rowSpan="3">-</td>
 </tr>
 <tr></tr>
 <tr>
  <td>
   The keys for cookies, or a <em>Keygrip</em> instance.
  </td>
 </tr>
 <tr>
  <td rowSpan="3" align="center">Context</td>
  <td colSpan="2"><em>new () => <a href="Context#type-context" title="The context object for each request.">!Context</a></em></td>
 </tr>
 <tr></tr>
 <tr>
  <td colSpan="2">
   The custom context constructor.
  </td>
 </tr>
</table>
</details>


## <code><ins>Middleware</ins>(</code><sub><br/>&nbsp;&nbsp;`ctx: !Context,`<br/>&nbsp;&nbsp;`next=: !Function,`<br/></sub><code>): <i>(!Promise|void)</i></code>
The function to handle requests which can be installed with the `.use` method.

 - <kbd><strong>ctx*</strong></kbd> <em><code><a href="Context#type-context" title="The context object for each request.">!Context</a></code></em>: The context.
 - <kbd>next</kbd> <em>`!Function`</em> (optional): The callback.