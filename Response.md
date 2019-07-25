Similarly to the request, the response API is accessed from `ctx.request`, but some methods are also available in the `ctx` itself.

<strong><a name="type-_goacontextdelegatedresponse">`_goa.ContextDelegatedResponse`</a></strong>: The response API available via Context.
<table>
 <thead><tr>
  <th>Name</th>
  <th>Type &amp; Description</th>
 </tr></thead>
 <tr>
  <td rowSpan="3" align="center"><strong>attachment*</strong></td>
  <td><em>function(string, ?): void</em></td>
 </tr>
 <tr></tr>
 <tr>
  <td>Set Content-Disposition header to "attachment" with optional <code>filename</code>.</td>
 </tr>
 <tr>
  <td rowSpan="3" align="center"><strong>redirect*</strong></td>
  <td><em>function(string, string=): void</em></td>
 </tr>
 <tr></tr>
 <tr>
  <td>Perform a 302 redirect to <code>url</code>. The string "back" is special-cased to provide Referrer support, when Referrer is not present <code>alt</code> or "/" is used. <em>Examples</em>:
- <code>this.redirect('back')</code>
- <code>this.redirect('back', '/index.html')</code>
- <code>this.redirect('/login')</code>
- <code>this.redirect('http://google.com')</code></td>
 </tr>
 <tr>
  <td rowSpan="3" align="center"><strong>remove*</strong></td>
  <td><em>function(string): void</em></td>
 </tr>
 <tr></tr>
 <tr>
  <td>Remove header <code>field</code>.</td>
 </tr>
 <tr>
  <td rowSpan="3" align="center"><strong>vary*</strong></td>
  <td><em>function(string): void</em></td>
 </tr>
 <tr></tr>
 <tr>
  <td>Vary on <code>field</code>.</td>
 </tr>
 <tr>
  <td rowSpan="3" align="center"><strong>set*</strong></td>
  <td><em>function((string | !Object), (string | !Array | number)=): void</em></td>
 </tr>
 <tr></tr>
 <tr>
  <td>Set header <code>field</code> to <code>val</code>, or pass an object of header fields. <em>Examples</em>:
- <code>this.set('Foo', ['bar', 'baz'])</code>
- <code>this.set('Accept', 'application/json')</code>
- <code>this.set({ Accept: 'text/plain', 'X-API-Key': 'tobi' })</code>.</td>
 </tr>
 <tr>
  <td rowSpan="3" align="center"><strong>append*</strong></td>
  <td><em>function(string, (string | !Array)): void</em></td>
 </tr>
 <tr></tr>
 <tr>
  <td>Append additional header <code>field</code> with value <code>val</code>. <em>Examples</em>:
- <code>this.append('Link', ['&lt;http://localhost&gt;', '&lt;http://localhost:3000>'])</code>
- <code>this.append('Set-Cookie', 'foo=bar; Path=/; HttpOnly')</code>
- <code>this.append('Warning', '199 Miscellaneous warning')</code></td>
 </tr>
 <tr>
  <td rowSpan="3" align="center"><strong>flushHeaders*</strong></td>
  <td><em>function(): void</em></td>
 </tr>
 <tr></tr>
 <tr>
  <td>Flush any set headers, and begin the body.</td>
 </tr>
 <tr>
  <td rowSpan="3" align="center"><strong>status*</strong></td>
  <td><em>number</em></td>
 </tr>
 <tr></tr>
 <tr>
  <td>Get/set response status code.</td>
 </tr>
 <tr>
  <td rowSpan="3" align="center"><strong>message*</strong></td>
  <td><em>string</em></td>
 </tr>
 <tr></tr>
 <tr>
  <td>Get/set response status message.</td>
 </tr>
 <tr>
  <td rowSpan="3" align="center"><strong>body*</strong></td>
  <td><em>(string | !Buffer | Object | <a href="https://nodejs.org/api/stream.html#stream" title="Body can be set as a stream to send data to clients.">!stream.Stream</a>)</em></td>
 </tr>
 <tr></tr>
 <tr>
  <td>Get/set response body.</td>
 </tr>
 <tr>
  <td rowSpan="3" align="center"><strong>length*</strong></td>
  <td><em>?number</em></td>
 </tr>
 <tr></tr>
 <tr>
  <td>Return parsed response <code>Content-Length</code> when present. Set <code>Content-Length</code> field to <code>n</code>.</td>
 </tr>
 <tr>
  <td rowSpan="3" align="center"><strong>type*</strong></td>
  <td><em>string</em></td>
 </tr>
 <tr></tr>
 <tr>
  <td>Return the response mime type void of parameters such as "charset". Set Content-Type response header with <code>type</code> through <code>mime.lookup()</code> when it does not contain a charset. <em>Examples</em>:
- <code>this.type = '.html'</code>
- <code>this.type = 'html'</code>
- <code>this.type = 'json'</code>
- <code>this.type = 'application/json'</code>
- <code>this.type = 'png'</code></td>
 </tr>
 <tr>
  <td rowSpan="3" align="center"><strong>lastModified*</strong></td>
  <td><em>(string | Date)</em></td>
 </tr>
 <tr></tr>
 <tr>
  <td>Get the Last-Modified date in Date form, if it exists. Set the Last-Modified date using a string or a Date. <em>Examples</em>:
- <code>this.response.lastModified = new Date()</code>
- <code>this.response.lastModified = '2013-09-13'</code></td>
 </tr>
 <tr>
  <td rowSpan="3" align="center"><strong>etag*</strong></td>
  <td><em>string</em></td>
 </tr>
 <tr></tr>
 <tr>
  <td>Get/Set the ETag of a response. This will normalize the quotes if necessary. <em>Examples</em>:
- <code>this.response.etag = 'md5hashsum'</code>
- <code>this.response.etag = '"md5hashsum"'</code>
- <code>this.response.etag = 'W/"123456789"'</code></td>
 </tr>
 <tr>
  <td rowSpan="3" align="center"><strong>headerSent*</strong></td>
  <td><em>boolean</em></td>
 </tr>
 <tr></tr>
 <tr>
  <td>Check if a header has been written to the socket.</td>
 </tr>
 <tr>
  <td rowSpan="3" align="center"><strong>writable*</strong></td>
  <td><em>boolean</em></td>
 </tr>
 <tr></tr>
 <tr>
  <td>Checks if the request is writable. Tests for the existence of the socket as <em>Node.JS</em> sometimes does not set it.</td>
 </tr>
</table>

The rest of the properties not delegated to the context, can only be referenced from the `ctx.request` object.

<strong><a name="type-_goabaseresponse">`_goa.BaseResponse`</a> extends <a href="#type-_goacontextdelegatedresponse" title="The response API available via Context.">`_goa.ContextDelegatedResponse`</a></strong>: The additional API not available via Context.
<table>
 <thead><tr>
  <th>Name</th>
  <th>Type &amp; Description</th>
 </tr></thead>
 <tr>
  <td rowSpan="3" align="center"><strong>socket*</strong></td>
  <td><em><a href="https://nodejs.org/api/net.html#net_class_net_socket" title="The socket underlying the request.">!net.Socket</a></em></td>
 </tr>
 <tr></tr>
 <tr>
  <td>Return the request socket.</td>
 </tr>
 <tr>
  <td rowSpan="3" align="center"><strong>header*</strong></td>
  <td><em>!Object&lt;string, string&gt;</em></td>
 </tr>
 <tr></tr>
 <tr>
  <td>Return response header (<em>OutgoingHttpHeaders</em>).</td>
 </tr>
 <tr>
  <td rowSpan="3" align="center"><strong>headers*</strong></td>
  <td><em>!Object&lt;string, string&gt;</em></td>
 </tr>
 <tr></tr>
 <tr>
  <td>Return response header, alias as <code>response.header</code> (<em>OutgoingHttpHeaders</em>).</td>
 </tr>
 <tr>
  <td rowSpan="3" align="center"><strong>is*</strong></td>
  <td><em>function((string | !Array&lt;string&gt;), ...string): (string | boolean)</em></td>
 </tr>
 <tr></tr>
 <tr>
  <td>Check whether the response is one of the listed types. Pretty much the same as <code>this.request.is()</code>.</td>
 </tr>
 <tr>
  <td rowSpan="3" align="center"><strong>get*</strong></td>
  <td><em>function(string): string</em></td>
 </tr>
 <tr></tr>
 <tr>
  <td>Return response header. <em>Examples</em>:
- <code>this.get('Content-Type')</code> =&gt; <code>"text/plain"</code>
- <code>this.get('content-type')</code> => <code>"text/plain"</code></td>
 </tr>
</table>

<strong><a name="type-_goaresponse">`_goa.Response`</a> extends <a href="#type-_goabaseresponse" title="The additional API not available via Context.">`_goa.BaseResponse`</a></strong>: The response object.
<table>
 <thead><tr>
  <th>Name</th>
  <th>Type &amp; Description</th>
 </tr></thead>
 <tr>
  <td rowSpan="3" align="center"><strong>app*</strong></td>
  <td><em><a href="Application#type-_goaapplication" title="The application interface.">!_goa.Application</a></em></td>
 </tr>
 <tr></tr>
 <tr>
  <td>The reference to the application.</td>
 </tr>
 <tr>
  <td rowSpan="3" align="center"><strong>ctx*</strong></td>
  <td><em><a href="Context#type-_goacontext" title="The context object for each request.">!_goa.Context</a></em></td>
 </tr>
 <tr></tr>
 <tr>
  <td>The reference to the context instance.</td>
 </tr>
 <tr>
  <td rowSpan="3" align="center"><strong>request*</strong></td>
  <td><em><a href="Request#type-_goarequest" title="The request object.">!_goa.Request</a></em></td>
 </tr>
 <tr></tr>
 <tr>
  <td>The reference to the request instance.</td>
 </tr>
 <tr>
  <td rowSpan="3" align="center"><strong>req*</strong></td>
  <td><em><a href="https://nodejs.org/api/http.html#http_class_http_incomingmessage" title="The first argument to the &quot;request&quot; event.">!http.IncomingMessage</a></em></td>
 </tr>
 <tr></tr>
 <tr>
  <td>The message from the client.</td>
 </tr>
 <tr>
  <td rowSpan="3" align="center"><strong>res*</strong></td>
  <td><em><a href="https://nodejs.org/api/http.html#http_class_http_serverresponse" title="The second parameter to the &quot;request&quot; event.">!http.ServerResponse</a></em></td>
 </tr>
 <tr></tr>
 <tr>
  <td>The response from the server.</td>
 </tr>
</table>
