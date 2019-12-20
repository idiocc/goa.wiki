Similarly to the request, the response API is accessed from `ctx.request`, but some methods are also available in the `ctx` itself.

__<a name="type-contextdelegatedresponse">`ContextDelegatedResponse`</a>__: The response API available via Context.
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
  <td><em>(string | !Buffer | Object | <a href="https://nodejs.org/api/stream.html#stream" title="Handles streaming data in Node.JS."><img src=".documentary/type-icons/node-odd.png" alt="Node.JS Docs">!stream.Stream</a>)</em></td>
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
```js
ctx.response.type = '.html'
ctx.response.type = 'html'
ctx.response.type = 'json'
ctx.response.type = 'application/json'
ctx.response.type = 'png'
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
```js
ctx.response.lastModified = new Date()
ctx.response.lastModified = '2013-09-13'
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
```js
ctx.response.etag = 'md5hashsum'
ctx.response.etag = '"md5hashsum"'
ctx.response.etag = 'W/"123456789"'
```
  </td>
 </tr>
 <tr>
  <td rowSpan="3" align="center"><ins>attachment</ins></td>
  <td><em>(filename?: string, options?: <a href="#type-contentdisposition" title="Options for setting the attachment.">!ContentDisposition</a>) => void</em></td>
 </tr>
 <tr></tr>
 <tr>
  <td>
   Set <strong>Content-Disposition</strong> header to "attachment" with optional <code>filename</code>.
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
```js
ctx.response.redirect('back')
ctx.response.redirect('back', '/index.html')
ctx.response.redirect('/login')
ctx.response.redirect('http://google.com')
```
  </td>
 </tr>
 <tr>
  <td rowSpan="3" align="center"><ins>remove</ins></td>
  <td><em>(field: string) => void</em></td>
 </tr>
 <tr></tr>
 <tr>
  <td>
   Remove header <code>field</code>.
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
```js
ctx.response.set('Foo', ['bar', 'baz'])
ctx.response.set('Accept', 'application/json')
ctx.response.set({ Accept: 'text/plain', 'X-API-Key': 'tobi' })
```
  </td>
 </tr>
 <tr>
  <td rowSpan="3" align="center"><ins>vary</ins></td>
  <td><em>(field: string) => void</em></td>
 </tr>
 <tr></tr>
 <tr>
  <td>
   Vary on <code>field</code>.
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
```js
ctx.response.append('Link', [
  '<http://localhost>',
  '<http://localhost:3000>',
])
ctx.response.append('Set-Cookie', 'foo=bar; Path=/; HttpOnly')
ctx.response.append('Warning', '199 Miscellaneous warning')
```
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

<details>
 <summary><strong><a name="type-contentdisposition"><code>ContentDisposition</code></a></strong>: Options for setting the attachment.</summary>

|   Name   |             Type             |    Description     |   Default    |
| -------- | ---------------------------- | ------------------ | ------------ |
| type     | <em>string</em>              | The type.          | `attachment` |
| fallback | <em>(boolean \| string)</em> | Fallback filename. | `true`       |
</details>

__<a name="type-baseresponse">`BaseResponse`</a> extends <a href="#type-contextdelegatedresponse" title="The response API available via Context.">`ContextDelegatedResponse`</a>__: The additional API not available via Context.
<table>
 <thead><tr>
  <th>Name</th>
  <th>Type &amp; Description</th>
 </tr></thead>
 <tr>
  <td rowSpan="3" align="center"><ins>socket</ins></td>
  <td><em><a href="https://nodejs.org/api/net.html#net_class_net_socket" title="A two-way communication channel between clients and servers."><img src=".documentary/type-icons/node-odd.png" alt="Node.JS Docs">!net.Socket</a></em></td>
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
  <td><em>(header: string) => string</em></td>
 </tr>
 <tr></tr>
 <tr>
  <td>

Return response header.
```js
ctx.response.get('Content-Type') // => "text/plain"
ctx.response.get('content-type') // => "text/plain"
```
  </td>
 </tr>
 <tr>
  <td rowSpan="3" align="center"><ins>is</ins></td>
  <td><em>(type: (!Array&lt;string&gt; | string), ...types: string[]) => (string | boolean)</em></td>
 </tr>
 <tr></tr>
 <tr>
  <td>
   Check whether the response is one of the listed types. Pretty much the same as <code>this.request.is()</code>.
  </td>
 </tr>
</table>

__<a name="type-response">`Response`</a> extends <a href="#type-baseresponse" title="The additional API not available via Context.">`BaseResponse`</a>__: The response object.
<table>
 <thead><tr>
  <th>Name</th>
  <th>Type &amp; Description</th>
 </tr></thead>
 <tr>
  <td rowSpan="3" align="center"><ins>app</ins></td>
  <td><em><a href="Application#type-application" title="The application interface.">!Application</a></em></td>
 </tr>
 <tr></tr>
 <tr>
  <td>
   The reference to the application.
  </td>
 </tr>
 <tr>
  <td rowSpan="3" align="center"><ins>ctx</ins></td>
  <td><em><a href="Context#type-context" title="The context object for each request.">!Context</a></em></td>
 </tr>
 <tr></tr>
 <tr>
  <td>
   The reference to the context instance.
  </td>
 </tr>
 <tr>
  <td rowSpan="3" align="center"><ins>request</ins></td>
  <td><em><a href="Request#type-request" title="The request object.">!Request</a></em></td>
 </tr>
 <tr></tr>
 <tr>
  <td>
   The reference to the request instance.
  </td>
 </tr>
 <tr>
  <td rowSpan="3" align="center"><ins>req</ins></td>
  <td><em><a href="https://nodejs.org/api/http.html#http_class_http_incomingmessage" title="A readable stream that receives data from the client in chunks. The first argument of the http.Server.on(&quot;request&quot;) event."><img src=".documentary/type-icons/node-even.png" alt="Node.JS Docs">!http.IncomingMessage</a></em></td>
 </tr>
 <tr></tr>
 <tr>
  <td>
   The message from the client.
  </td>
 </tr>
 <tr>
  <td rowSpan="3" align="center"><ins>res</ins></td>
  <td><em><a href="https://nodejs.org/api/http.html#http_class_http_serverresponse" title="A writable stream that communicates data to the client. The second argument of the http.Server.on(&quot;request&quot;) event."><img src=".documentary/type-icons/node-odd.png" alt="Node.JS Docs">!http.ServerResponse</a></em></td>
 </tr>
 <tr></tr>
 <tr>
  <td>
   The response from the server.
  </td>
 </tr>
</table>
