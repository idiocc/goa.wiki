The context is created from the base prototype for each request. It can be used to quickly access the request and response APIs, like negotiating content-encoding, or writing an object to `body` to get it serialised as JSON.

<table>
<tr><th>Table Of Contents</th></tr>
<tr><td>

<a name="table-of-contents"></a>

* [`Context`](#type-context)
* [`ContextDelegatedResponse`](#type-contextdelegatedresponse)
* [`ContextDelegatedRequest`](#type-contextdelegatedrequest)
<img src="https://github.com/idiocc/goa/blob/master/doc-wiki/context.gif" alt="Context API">

</td></tr>
</table>

The total context consists of
- the _BaseContext_ class,
- the Request API from the _ContextDelegatedRequest_
- and the Response API from the _ContextDelegatedResponse_.

This allows to write the delegator classes, which are then extended both by the context, and the request/response objects themselves. This is consistent with how Koa typings were written.

__<a name="type-context">`Context`</a> extends <a href="#type-contextdelegatedresponse" title="The response API available via Context.">`ContextDelegatedResponse`</a>, <a href="#type-contextdelegatedrequest" title="The request API available via Context.">`ContextDelegatedRequest`</a>__: The context object for each request.
<table>
 <thead><tr>
  <th>Name</th>
  <th>Type &amp; Description</th>
 </tr></thead>
 <tr>
  <td rowSpan="3" align="center"><ins>cookies</ins></td>
  <td><em><a href="https://github.com/idiocc/cookies/wiki/Cookies#type-cookies" title="The interface for Cookies: signed and unsigned cookies based on Keygrip.">!Cookies</a></em></td>
 </tr>
 <tr></tr>
 <tr>
  <td>
   The cookies instance.
  </td>
 </tr>
 <tr>
  <td rowSpan="3" align="center"><ins>respond</ins></td>
  <td><em>boolean</em></td>
 </tr>
 <tr></tr>
 <tr>
  <td>
   To bypass Koa's built-in response handling, you may explicitly set <code>ctx.respond = false;</code>
  </td>
 </tr>
 <tr>
  <td rowSpan="3" align="center"><ins>originalUrl</ins></td>
  <td><em>string</em></td>
 </tr>
 <tr></tr>
 <tr>
  <td>
   Get request original URL.
  </td>
 </tr>
 <tr>
  <td rowSpan="3" align="center"><ins>state</ins></td>
  <td><em>Object</em></td>
 </tr>
 <tr></tr>
 <tr>
  <td>
   The recommended namespace for passing information through middleware and to your frontend views.
  </td>
 </tr>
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
  <td rowSpan="3" align="center"><ins>response</ins></td>
  <td><em><a href="Response#type-response" title="The response object.">!Response</a></em></td>
 </tr>
 <tr></tr>
 <tr>
  <td>
   The reference to the response instance.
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
 <tr>
  <td rowSpan="3" align="center"><ins>inspect</ins></td>
  <td><em>() => !Object</em></td>
 </tr>
 <tr></tr>
 <tr>
  <td>
   <code>util.inspect()</code> implementation, which just returns the JSON output.
  </td>
 </tr>
 <tr>
  <td rowSpan="3" align="center"><ins>toJSON</ins></td>
  <td><em>() => !Object</em></td>
 </tr>
 <tr></tr>
 <tr>
  <td>
   Return JSON representation.
  </td>
 </tr>
 <tr>
  <td rowSpan="3" align="center"><ins>assert</ins></td>
  <td><em>(value: *, status: number, message?: string, opts?: !Object) => ?</em></td>
 </tr>
 <tr></tr>
 <tr>
  <td>
   Similar to .throw(), adds assertion.
```js
ctx.assert(ctx.user, 401, 'Please login!')
```
  </td>
 </tr>
 <tr>
  <td rowSpan="3" align="center"><ins>throw</ins></td>
  <td><em>(status?: number, message?: string, props?: string) => ?</em></td>
 </tr>
 <tr></tr>
 <tr>
  <td>

Throw an error with `msg` and optional `status` defaulting to 500. Note that these are user-level errors, and the message may be exposed to the client.
```js
ctx.throw(403)
ctx.throw(400, 'name required')
ctx.throw('something exploded')
ctx.throw(new Error('invalid'))
ctx.throw(400, new Error('invalid'))
```
  </td>
 </tr>
 <tr>
  <td rowSpan="3" align="center"><ins>onerror</ins></td>
  <td><em>(error: !Error) => ?</em></td>
 </tr>
 <tr></tr>
 <tr>
  <td>
   Default error handling.
  </td>
 </tr>
</table>

The base _Context_ contains the cookies, error throwing, state and other APIs, and also allows to access the request and response instances.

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
  <td><em>(filename: string, options: !ContentDisposition) => void</em></td>
 </tr>
 <tr></tr>
 <tr>
  <td>
   Set Content-Disposition header to "attachment" with optional <code>filename</code>.<br/>
   <kbd><strong>filename*</strong></kbd> <em><code>string</code></em>: The filename.<br/>
   <kbd><strong>options*</strong></kbd> <em><code>!ContentDisposition</code></em>: Options.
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

The methods from the [_Response_](Response) API are proxied in the context.

__<a name="type-contextdelegatedrequest">`ContextDelegatedRequest`</a>__: The request API available via Context.
<table>
 <thead><tr>
  <th>Name</th>
  <th>Type &amp; Description</th>
 </tr></thead>
 <tr>
  <td rowSpan="3" align="center"><ins>querystring</ins></td>
  <td><em>string</em></td>
 </tr>
 <tr></tr>
 <tr>
  <td>
   Get/Set query string.
  </td>
 </tr>
 <tr>
  <td rowSpan="3" align="center"><ins>idempotent</ins></td>
  <td><em>boolean</em></td>
 </tr>
 <tr></tr>
 <tr>
  <td>
   Check if the request is idempotent.
  </td>
 </tr>
 <tr>
  <td rowSpan="3" align="center"><ins>socket</ins></td>
  <td><em><a href="https://nodejs.org/api/net.html#net_class_net_socket" title="The socket underlying the request.">net.Socket</a></em></td>
 </tr>
 <tr></tr>
 <tr>
  <td>
   Return the request socket.
  </td>
 </tr>
 <tr>
  <td rowSpan="3" align="center"><ins>search</ins></td>
  <td><em>string</em></td>
 </tr>
 <tr></tr>
 <tr>
  <td>
   Get the search string. Same as the querystring except it includes the leading ?. Set the search string. Same as <code>response.querystring=</code> but included for ubiquity.
  </td>
 </tr>
 <tr>
  <td rowSpan="3" align="center"><ins>method</ins></td>
  <td><em>string</em></td>
 </tr>
 <tr></tr>
 <tr>
  <td>
   Get/Set request method.
  </td>
 </tr>
 <tr>
  <td rowSpan="3" align="center"><ins>query</ins></td>
  <td><em>(!Object | string)</em></td>
 </tr>
 <tr></tr>
 <tr>
  <td>
   Get parsed query-string. Set query-string as an object.
  </td>
 </tr>
 <tr>
  <td rowSpan="3" align="center"><ins>path</ins></td>
  <td><em>string</em></td>
 </tr>
 <tr></tr>
 <tr>
  <td>
   Get request pathname. Set pathname, retaining the query-string when present.
  </td>
 </tr>
 <tr>
  <td rowSpan="3" align="center"><ins>url</ins></td>
  <td><em>string</em></td>
 </tr>
 <tr></tr>
 <tr>
  <td>
   Get/Set request URL.
  </td>
 </tr>
 <tr>
  <td rowSpan="3" align="center"><ins>accept</ins></td>
  <td><em><a href="https://github.com/idiocc/accepts/wiki/Accepts#type-_goaaccepts" title="The _Accepts_ API.">Accepts</a></em></td>
 </tr>
 <tr></tr>
 <tr>
  <td>
   Get accept object. Lazily memoized.
  </td>
 </tr>
 <tr>
  <td rowSpan="3" align="center"><ins>origin</ins></td>
  <td><em>string</em></td>
 </tr>
 <tr></tr>
 <tr>
  <td>
   Get origin of URL.
  </td>
 </tr>
 <tr>
  <td rowSpan="3" align="center"><ins>href</ins></td>
  <td><em>string</em></td>
 </tr>
 <tr></tr>
 <tr>
  <td>
   Get full request URL.
  </td>
 </tr>
 <tr>
  <td rowSpan="3" align="center"><ins>subdomains</ins></td>
  <td><em>!Array&lt;string&gt;</em></td>
 </tr>
 <tr></tr>
 <tr>
  <td>
   Return subdomains as an array.
   Subdomains are the dot-separated parts of the host before the main domain of the app. By default, the domain of the app is assumed to be the last two parts of the host. This can be changed by setting <code>app.subdomainOffset</code>. For example, if the domain is "tobi.ferrets.example.com":
   <li>If <code>app.subdomainOffset</code> is not set, this.subdomains is <code>["ferrets", "tobi"]</code>.</li>
   <li>If <code>app.subdomainOffset</code> is 3, this.subdomains is <code>["tobi"]</code>.</li>
  </td>
 </tr>
 <tr>
  <td rowSpan="3" align="center"><ins>protocol</ins></td>
  <td><em>string</em></td>
 </tr>
 <tr></tr>
 <tr>
  <td>
   Return the protocol string "http" or "https" when requested with TLS. When the proxy setting is enabled the "X-Forwarded-Proto" header is enabled the "X-Forwarded-Proto" header a reverse proxy that supplies https for you this may be enabled.
  </td>
 </tr>
 <tr>
  <td rowSpan="3" align="center"><ins>host</ins></td>
  <td><em>string</em></td>
 </tr>
 <tr></tr>
 <tr>
  <td>
   Parse the "Host" header field host and support X-Forwarded-Host when a proxy is enabled.
  </td>
 </tr>
 <tr>
  <td rowSpan="3" align="center"><ins>hostname</ins></td>
  <td><em>string</em></td>
 </tr>
 <tr></tr>
 <tr>
  <td>
   Parse the "Host" header field hostname and support X-Forwarded-Host when a proxy is enabled.
  </td>
 </tr>
 <tr>
  <td rowSpan="3" align="center"><ins>URL</ins></td>
  <td><em>(<a href="https://nodejs.org/api/url.html#url_class_url" title="Browser-compatible URL class, implemented by following the `WHATWG` URL Standard.">url.URL</a> | Object)</em></td>
 </tr>
 <tr></tr>
 <tr>
  <td>
   Get WHATWG parsed URL object.
  </td>
 </tr>
 <tr>
  <td rowSpan="3" align="center"><ins>header</ins></td>
  <td><em>!Object&lt;string, string&gt;</em></td>
 </tr>
 <tr></tr>
 <tr>
  <td>
   Return request header.
  </td>
 </tr>
 <tr>
  <td rowSpan="3" align="center"><ins>headers</ins></td>
  <td><em>!Object&lt;string, string&gt;</em></td>
 </tr>
 <tr></tr>
 <tr>
  <td>
   Return request header, alias as <code>request.header</code>.
  </td>
 </tr>
 <tr>
  <td rowSpan="3" align="center"><ins>secure</ins></td>
  <td><em>boolean</em></td>
 </tr>
 <tr></tr>
 <tr>
  <td>
   Short-hand for: <code>this.protocol == 'https'</code>.
  </td>
 </tr>
 <tr>
  <td rowSpan="3" align="center"><ins>stale</ins></td>
  <td><em>boolean</em></td>
 </tr>
 <tr></tr>
 <tr>
  <td>
   Check if the request is stale, aka "Last-Modified" and / or the "ETag" for the resource has changed.
  </td>
 </tr>
 <tr>
  <td rowSpan="3" align="center"><ins>fresh</ins></td>
  <td><em>boolean</em></td>
 </tr>
 <tr></tr>
 <tr>
  <td>
   Check if the request is fresh, aka Last-Modified and/or the ETag still match.
  </td>
 </tr>
 <tr>
  <td rowSpan="3" align="center"><ins>ips</ins></td>
  <td><em>!Array&lt;string&gt;</em></td>
 </tr>
 <tr></tr>
 <tr>
  <td>
   When <code>app.proxy</code> is <code>true</code>, parse the "X-Forwarded-For" ip address list. For example if the value were "client, proxy1, proxy2" you would receive the array <code>["client", "proxy1", "proxy2"]</code> where "proxy2" is the furthest down-stream.
  </td>
 </tr>
 <tr>
  <td rowSpan="3" align="center"><ins>ip</ins></td>
  <td><em>string</em></td>
 </tr>
 <tr></tr>
 <tr>
  <td>
   Request remote address. Supports X-Forwarded-For when app.proxy is true.
  </td>
 </tr>
 <tr>
  <td rowSpan="3" align="center"><ins>acceptsLanguages</ins></td>
  <td><em>(language?: (!Array&lt;string&gt; | string), ...languages: string[]) => (string | !Array&lt;string&gt; | boolean)</em></td>
 </tr>
 <tr></tr>
 <tr>
  <td>
   Return accepted languages or best fit based on <code>langs</code>. Given <code>Accept-Language: en;q=0.8, es, pt</code> an array sorted by quality is returned: <code>['es', 'pt', 'en']</code>.<br/>
   <kbd>language</kbd> <em><code>(!Array&lt;string&gt; \| string)</code></em> (optional): The language to check as a parameter, or multiple languages as an array.<br/>
   <kbd>...languages</kbd> <em><code>string</code></em> (optional): Languages to check as parameters.
  </td>
 </tr>
 <tr>
  <td rowSpan="3" align="center"><ins>acceptsEncodings</ins></td>
  <td><em>(encoding?: (!Array&lt;string&gt; | string), ...encodings: string[]) => (string | !Array&lt;string&gt; | boolean)</em></td>
 </tr>
 <tr></tr>
 <tr>
  <td>
   Return accepted encodings or best fit based on <code>encodings</code>. Given <code>Accept-Encoding: gzip, deflate</code> an array sorted by quality is returned: <code>['gzip', 'deflate']</code>.<br/>
   <kbd>encoding</kbd> <em><code>(!Array&lt;string&gt; \| string)</code></em> (optional): The encoding to check as a parameter, or multiple encodings as an array.<br/>
   <kbd>...encodings</kbd> <em><code>string</code></em> (optional): Encodings to check as parameters.
  </td>
 </tr>
 <tr>
  <td rowSpan="3" align="center"><ins>acceptsCharsets</ins></td>
  <td><em>(charset?: (!Array&lt;string&gt; | string), ...charsets: string[]) => (string | !Array&lt;string&gt; | boolean)</em></td>
 </tr>
 <tr></tr>
 <tr>
  <td>
   Return accepted charsets or best fit based on <code>charsets</code>. Given <code>Accept-Charset: utf-8, iso-8859-1;q=0.2, utf-7;q=0.5</code> an array sorted by quality is returned: <code>['utf-8', 'utf-7', 'iso-8859-1']</code>.<br/>
   <kbd>charset</kbd> <em><code>(!Array&lt;string&gt; \| string)</code></em> (optional): The charset to check as a parameter, or multiple charsets as an array.<br/>
   <kbd>...charsets</kbd> <em><code>string</code></em> (optional): Charsets to check as parameters.
  </td>
 </tr>
 <tr>
  <td rowSpan="3" align="center"><ins>accepts</ins></td>
  <td><em>(type?: (!Array&lt;string&gt; | string), ...types: string[]) => (string | !Array&lt;string&gt; | boolean)</em></td>
 </tr>
 <tr></tr>
 <tr>
  <td>

Check if the given `type(s)` is acceptable, returning the best match when true, otherwise `false`, in which case you should respond with 406 "Not Acceptable".

The `type` value may be a single mime type string such as "application/json", the extension name such as "json" or an array `["json", "html", "text/plain"]`. When a list or array is given the _best_ match, if any is returned. When no types are given as arguments, returns all types accepted by the client in the preference order.<br/>
<kbd>type</kbd> <em><code>(!Array&lt;string&gt; \| string)</code></em> (optional): The type to check as a parameter, or multiple types as an array.<br/>
<kbd>...types</kbd> <em>`string`</em> (optional): Types to check as parameters.
_Examples:_
- Accept: text/html
```js
ctx.request.accepts('html')
// => "html"
```
- Accept: text/*, application/json
```js
ctx.request.accepts('html')
// => "html"
ctx.request.accepts('text/html')
// => "text/html"
ctx.request.accepts('json', 'text')
// => "json"
ctx.request.accepts('application/json')
// => "application/json"
```
- Accept: text/*, application/json
```js
ctx.request.accepts('image/png')
// => false
ctx.request.accepts('png')
// => false
```
- Accept: text/*;q=.5, application/json
```js
ctx.request.accepts(['html', 'json'])
// => "json"
ctx.request.accepts('html', 'json')
// => "json"
```
- Accept: application/*;q=0.2, image/jpeg;q=0.8, text/html, text/plain
```js
ctx.request.accepts([
  "text/html", "text/plain",
  "image/jpeg", "application/*",
])
```
  </td>
 </tr>
 <tr>
  <td rowSpan="3" align="center"><ins>get</ins></td>
  <td><em>(header: string) => string</em></td>
 </tr>
 <tr></tr>
 <tr>
  <td>

Return request header. The `Referrer` header field is special-cased, both `Referrer` and `Referer` are interchangeable.<br/>
<kbd><strong>header*</strong></kbd> <em>`string`</em>: The name of the header to get.
```js
ctx.request.get('Content-Type') // => "text/plain"
ctx.request.get('content-type') //  => "text/plain"
ctx.request.get('Something') // => undefined
```
  </td>
 </tr>
 <tr>
  <td rowSpan="3" align="center"><ins>is</ins></td>
  <td><em>(type: (!Array&lt;string&gt; | string), ...types: string[]) => (string | boolean | null)</em></td>
 </tr>
 <tr></tr>
 <tr>
  <td>

Check if the incoming request contains the "Content-Type" header field, and it contains any of the give mime `type`s. If there is no request body, `null` is returned. If there is no content type, `false` is returned. Otherwise, it returns the first `type` that matches.<br/>
<kbd><strong>type*</strong></kbd> <em><code>(!Array&lt;string&gt; \| string)</code></em>: The type to check as a parameter, or multiple types as an array.<br/>
<kbd>...types</kbd> <em>`string`</em> (optional): Types to check as parameters.
_Examples_:
- With Content-Type: text/html; charset=utf-8
```js
ctx.request.is('html')
// => 'html'
ctx.request.is('text/html')
// => 'text/html'
ctx.request.is('text/*', 'application/json')
// => 'text/html'
```
- When Content-Type is application/json
```js
ctx.request.is('json', 'urlencoded')
// => 'json'
ctx.request.is('application/json')
// => 'application/json'
ctx.request.is('html', 'application/*')
// => 'application/json'
ctx.request.is('html')
// => false
```
  </td>
 </tr>
</table>

The methods from the [_Request_](Request) API are also available in the context for easier access.