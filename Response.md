Similarly to the request, the response API is accessed from `ctx.request`, but some methods are also available in the `ctx` itself.

<strong><a name="type-_goacontextdelegatedresponse">`_goa.ContextDelegatedResponse`</a></strong>: The response API available via Context.
<table>
 <thead><tr>
  <th>Name</th>
  <th>Type &amp; Description</th>
 </tr></thead>
 <tr>
  <td rowSpan="3" align="center"><ins>status</ins></td>
  <td><em>number</em></td>
 </tr>
 <tr></tr>
 <tr>
  <td>
   Get/set response status code.
  </td>
 </tr>
 <tr>
  <td rowSpan="3" align="center"><ins>message</ins></td>
  <td><em>string</em></td>
 </tr>
 <tr></tr>
 <tr>
  <td>
   Get/set response status message.
  </td>
 </tr>
 <tr>
  <td rowSpan="3" align="center"><ins>body</ins></td>
  <td><em>(string | !Buffer | Object | <a href="https://nodejs.org/api/stream.html#stream" title="Body can be set as a stream to send data to clients.">!stream.Stream</a>)</em></td>
 </tr>
 <tr></tr>
 <tr>
  <td>
   Get/set response body.
  </td>
 </tr>
 <tr>
  <td rowSpan="3" align="center"><ins>length</ins></td>
  <td><em>?number</em></td>
 </tr>
 <tr></tr>
 <tr>
  <td>
   Return parsed response <code>Content-Length</code> when present. Set <code>Content-Length</code> field to <code>n</code>.
  </td>
 </tr>
 <tr>
  <td rowSpan="3" align="center"><ins>type</ins></td>
  <td><em>string</em></td>
 </tr>
 <tr></tr>
 <tr>
  <td>

Return the response mime type void of parameters such as "charset". Set Content-Type response header with `type` through `mime.lookup()` when it does not contain a charset.

_Examples_:

```js
this.type = '.html'
this.type = 'html'
this.type = 'json'
this.type = 'application/json'
this.type = 'png'
```
  </td>
 </tr>
 <tr>
  <td rowSpan="3" align="center"><ins>writable</ins></td>
  <td><em>boolean</em></td>
 </tr>
 <tr></tr>
 <tr>
  <td>
   Checks if the request is writable. Tests for the existence of the socket as <em>Node.JS</em> sometimes does not set it.
  </td>
 </tr>
 <tr>
  <td rowSpan="3" align="center"><ins>lastModified</ins></td>
  <td><em>(string | Date)</em></td>
 </tr>
 <tr></tr>
 <tr>
  <td>

Get the Last-Modified date in Date form, if it exists. Set the Last-Modified date using a string or a Date.

_Examples_:

```js
this.response.lastModified = new Date()
this.response.lastModified = '2013-09-13'
```
  </td>
 </tr>
 <tr>
  <td rowSpan="3" align="center"><ins>headerSent</ins></td>
  <td><em>boolean</em></td>
 </tr>
 <tr></tr>
 <tr>
  <td>
   Check if a header has been written to the socket.
  </td>
 </tr>
 <tr>
  <td rowSpan="3" align="center"><ins>etag</ins></td>
  <td><em>string</em></td>
 </tr>
 <tr></tr>
 <tr>
  <td>

Get/Set the ETag of a response. This will normalize the quotes if necessary.

_Examples_:

```js
this.response.etag = 'md5hashsum'
this.response.etag = '"md5hashsum"'
this.response.etag = 'W/"123456789"'
```
  </td>
 </tr>
 <tr>
  <td rowSpan="3" align="center"><ins>attachment</ins></td>
  <td><em>(filename: string, options: !_goa.ContentDisposition) => void</em></td>
 </tr>
 <tr></tr>
 <tr>
  <td>
   Set Content-Disposition header to "attachment" with optional <code>filename</code>.<br/>
   <kbd><strong>filename*</strong></kbd> <em><code>string</code></em>: The filename.<br/>
   <kbd><strong>options*</strong></kbd> <em><code>!_goa.ContentDisposition</code></em>: Options.
  </td>
 </tr>
 <tr>
  <td rowSpan="3" align="center"><ins>redirect</ins></td>
  <td><em>(url: string, referrer?: string) => void</em></td>
 </tr>
 <tr></tr>
 <tr>
  <td>

Perform a 302 redirect to `url`. The string "back" is special-cased to provide Referrer support, when Referrer is not present `alt` or "/" is used.

_Examples_:

```js
this.redirect('back')
this.redirect('back', '/index.html')
this.redirect('/login')
this.redirect('http://google.com')
```
<br/>
<kbd><strong>url*</strong></kbd> <em>`string`</em>: The URL to redirect to.<br/>
<kbd>referrer</kbd> <em>`string`</em> (optional): The referrer to set when redirecting.
  </td>
 </tr>
 <tr>
  <td rowSpan="3" align="center"><ins>remove</ins></td>
  <td><em>(field: string) => void</em></td>
 </tr>
 <tr></tr>
 <tr>
  <td>
   Remove header <code>field</code>.<br/>
   <kbd><strong>field*</strong></kbd> <em><code>string</code></em>: The name of the header to remove.
  </td>
 </tr>
 <tr>
  <td rowSpan="3" align="center"><ins>set</ins></td>
  <td><em>(field: (string | !Object), val?: (string | !Array | number)) => void</em></td>
 </tr>
 <tr></tr>
 <tr>
  <td>

Set header `field` to `val`, or pass an object of header fields.

_Examples_:

```js
this.set('Foo', ['bar', 'baz'])
this.set('Accept', 'application/json')
this.set({ Accept: 'text/plain', 'X-API-Key': 'tobi' })
```
<br/>
<kbd><strong>field*</strong></kbd> <em><code>(string \| !Object)</code></em>: The field to set, or an object of header fields.<br/>
<kbd>val</kbd> <em><code>(string \| !Array \| number)</code></em> (optional): The value to set, when passing a single field.
  </td>
 </tr>
 <tr>
  <td rowSpan="3" align="center"><ins>vary</ins></td>
  <td><em>(field: string) => void</em></td>
 </tr>
 <tr></tr>
 <tr>
  <td>
   Vary on <code>field</code>.<br/>
   <kbd><strong>field*</strong></kbd> <em><code>string</code></em>: The name of the header to vary on.
  </td>
 </tr>
 <tr>
  <td rowSpan="3" align="center"><ins>append</ins></td>
  <td><em>(field: string, val: (string | !Array)) => void</em></td>
 </tr>
 <tr></tr>
 <tr>
  <td>

Append additional header `field` with value `val`.

_Examples_:

```js
this.append('Link', ['<http://localhost>',
                     '<http://localhost:3000>'])
this.append('Set-Cookie', 'foo=bar; Path=/; HttpOnly')
this.append('Warning', '199 Miscellaneous warning')
```
<br/>
<kbd><strong>field*</strong></kbd> <em>`string`</em>: The header name to append values to.<br/>
<kbd><strong>val*</strong></kbd> <em><code>(string \| !Array)</code></em>: The value or values to append.
  </td>
 </tr>
 <tr>
  <td rowSpan="3" align="center"><ins>flushHeaders</ins></td>
  <td><em>() => void</em></td>
 </tr>
 <tr></tr>
 <tr>
  <td>
   Flush any set headers, and begin the body.
  </td>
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
  <td rowSpan="3" align="center"><ins>socket</ins></td>
  <td><em><a href="https://nodejs.org/api/net.html#net_class_net_socket" title="The socket underlying the request.">!net.Socket</a></em></td>
 </tr>
 <tr></tr>
 <tr>
  <td>
   Return the request socket.
  </td>
 </tr>
 <tr>
  <td rowSpan="3" align="center"><ins>header</ins></td>
  <td><em>!Object&lt;string, string&gt;</em></td>
 </tr>
 <tr></tr>
 <tr>
  <td>
   Return response header (<em>OutgoingHttpHeaders</em>).
  </td>
 </tr>
 <tr>
  <td rowSpan="3" align="center"><ins>headers</ins></td>
  <td><em>!Object&lt;string, string&gt;</em></td>
 </tr>
 <tr></tr>
 <tr>
  <td>
   Return response header, alias as <code>response.header</code> (<em>OutgoingHttpHeaders</em>).
  </td>
 </tr>
 <tr>
  <td rowSpan="3" align="center"><ins>get</ins></td>
  <td><em>(arg0: string) => string</em></td>
 </tr>
 <tr></tr>
 <tr>
  <td>

Return response header.

_Examples_:

```js
this.get('Content-Type') // => "text/plain"
this.get('content-type') // => "text/plain"
```
  </td>
 </tr>
 <tr>
  <td rowSpan="3" align="center"><ins>is</ins></td>
  <td><em>(arg0: (string | !Array&lt;string&gt;), ...args: string[]) => (string | boolean)</em></td>
 </tr>
 <tr></tr>
 <tr>
  <td>
   Check whether the response is one of the listed types. Pretty much the same as <code>this.request.is()</code>.
  </td>
 </tr>
</table>

<strong><a name="type-_goaresponse">`_goa.Response`</a> extends <a href="#type-_goabaseresponse" title="The additional API not available via Context.">`_goa.BaseResponse`</a></strong>: The response object.
<table>
 <thead><tr>
  <th>Name</th>
  <th>Type &amp; Description</th>
 </tr></thead>
 <tr>
  <td rowSpan="3" align="center"><ins>app</ins></td>
  <td><em><a href="Application#type-_goaapplication" title="The application interface.">!_goa.Application</a></em></td>
 </tr>
 <tr></tr>
 <tr>
  <td>
   The reference to the application.
  </td>
 </tr>
 <tr>
  <td rowSpan="3" align="center"><ins>ctx</ins></td>
  <td><em><a href="Context#type-_goacontext" title="The context object for each request.">!_goa.Context</a></em></td>
 </tr>
 <tr></tr>
 <tr>
  <td>
   The reference to the context instance.
  </td>
 </tr>
 <tr>
  <td rowSpan="3" align="center"><ins>request</ins></td>
  <td><em><a href="Request#type-_goarequest" title="The request object.">!_goa.Request</a></em></td>
 </tr>
 <tr></tr>
 <tr>
  <td>
   The reference to the request instance.
  </td>
 </tr>
 <tr>
  <td rowSpan="3" align="center"><ins>req</ins></td>
  <td><em><a href="https://nodejs.org/api/http.html#http_class_http_incomingmessage" title="A readable stream that receives data from the client in chunks. The first argument of the http.Server.on(&quot;request&quot;) event.">!http.IncomingMessage</a></em></td>
 </tr>
 <tr></tr>
 <tr>
  <td>
   The message from the client.
  </td>
 </tr>
 <tr>
  <td rowSpan="3" align="center"><ins>res</ins></td>
  <td><em><a href="https://nodejs.org/api/http.html#http_class_http_serverresponse" title="A writable stream that communicates data to the client. The second argument of the http.Server.on(&quot;request&quot;) event.">!http.ServerResponse</a></em></td>
 </tr>
 <tr></tr>
 <tr>
  <td>
   The response from the server.
  </td>
 </tr>
</table>
