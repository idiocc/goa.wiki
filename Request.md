The Koa's request API is accessed via the `ctx.request` method and is called _ContextDelegatedRequest_. It is context delegated because this API is available directly from the context object `ctx`, e.g.,

```js
ctx.request.acceptsCharsets ===
ctx.acceptsCharsets
```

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
  <td><em><a href="https://nodejs.org/api/net.html#net_class_net_socket" title="A two-way communication channel between clients and servers."><img src=".documentary/type-icons/node-odd.png" alt="Node.JS Docs">net.Socket</a></em></td>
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
  <td><em><a href="https://github.com/idiocc/accepts/wiki/Accepts#type-accepts" title="Higher-Level Content Negotiation.">Accepts</a></em></td>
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
  <td><em>(<a href="https://nodejs.org/api/url.html#url_class_url" title="Browser-compatible URL class, implemented by following the `WHATWG` URL Standard."><img src=".documentary/type-icons/node-even.png" alt="Node.JS Docs">url.URL</a> | Object)</em></td>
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
   Return accepted languages or best fit based on <code>langs</code>. Given <code>Accept-Language: en;q=0.8, es, pt</code> an array sorted by quality is returned: <code>['es', 'pt', 'en']</code>.
  </td>
 </tr>
 <tr>
  <td rowSpan="3" align="center"><ins>acceptsEncodings</ins></td>
  <td><em>(encoding?: (!Array&lt;string&gt; | string), ...encodings: string[]) => (string | !Array&lt;string&gt; | boolean)</em></td>
 </tr>
 <tr></tr>
 <tr>
  <td>
   Return accepted encodings or best fit based on <code>encodings</code>. Given <code>Accept-Encoding: gzip, deflate</code> an array sorted by quality is returned: <code>['gzip', 'deflate']</code>.
  </td>
 </tr>
 <tr>
  <td rowSpan="3" align="center"><ins>acceptsCharsets</ins></td>
  <td><em>(charset?: (!Array&lt;string&gt; | string), ...charsets: string[]) => (string | !Array&lt;string&gt; | boolean)</em></td>
 </tr>
 <tr></tr>
 <tr>
  <td>
   Return accepted charsets or best fit based on <code>charsets</code>. Given <code>Accept-Charset: utf-8, iso-8859-1;q=0.2, utf-7;q=0.5</code> an array sorted by quality is returned: <code>['utf-8', 'utf-7', 'iso-8859-1']</code>.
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

The `type` value may be a single mime type string such as "application/json", the extension name such as "json" or an array `["json", "html", "text/plain"]`. When a list or array is given the _best_ match, if any is returned. When no types are given as arguments, returns all types accepted by the client in the preference order.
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

Return request header. The `Referrer` header field is special-cased, both `Referrer` and `Referer` are interchangeable.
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

Check if the incoming request contains the "Content-Type" header field, and it contains any of the give mime `type`s. If there is no request body, `null` is returned. If there is no content type, `false` is returned. Otherwise, it returns the first `type` that matches.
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

The raw request is referenced in the `ctx.req` property.

In addition, there are some properties which are not delegated to the context, and can only be retrieved via the `ctx.request` object.

__<a name="type-baserequest">`BaseRequest`</a> extends <a href="#type-contextdelegatedrequest" title="The request API available via Context.">`ContextDelegatedRequest`</a>__: The additional API not available via Context.
<table>
 <thead><tr>
  <th>Name</th>
  <th>Type &amp; Description</th>
 </tr></thead>
 <tr>
  <td rowSpan="3" align="center"><ins>charset</ins></td>
  <td><em>string</em></td>
 </tr>
 <tr></tr>
 <tr>
  <td>
   Get the charset when present or undefined.
  </td>
 </tr>
 <tr>
  <td rowSpan="3" align="center"><ins>length</ins></td>
  <td><em>?number</em></td>
 </tr>
 <tr></tr>
 <tr>
  <td>
   Return parsed Content-Length when present.
  </td>
 </tr>
 <tr>
  <td rowSpan="3" align="center"><ins>type</ins></td>
  <td><em>string</em></td>
 </tr>
 <tr></tr>
 <tr>
  <td>
   Return the request mime type void of parameters such as "charset".
  </td>
 </tr>
</table>

__<a name="type-request">`Request`</a> extends <a href="#type-baserequest" title="The additional API not available via Context.">`BaseRequest`</a>__: The request object.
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
  <td rowSpan="3" align="center"><ins>response</ins></td>
  <td><em><a href="Response#type-response" title="The response object.">!Response</a></em></td>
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
 <tr>
  <td rowSpan="3" align="center"><ins>originalUrl</ins></td>
  <td><em>string</em></td>
 </tr>
 <tr></tr>
 <tr>
  <td>
   The original url set by the <code>parseurl</code> package.
  </td>
 </tr>
</table>

