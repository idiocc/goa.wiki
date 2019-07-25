The Koa's request API is accessed via the `ctx.request` method and is called _ContextDelegatedRequest_. It is context delegated because this API is available directly from the context object `ctx`, e.g.,

```js
ctx.request.acceptsCharsets ===
ctx.acceptsCharsets
```

<strong><a name="type-_goacontextdelegatedrequest">`_goa.ContextDelegatedRequest`</a></strong>: The request API available via Context.
<table>
 <thead><tr>
  <th>Name</th>
  <th>Type &amp; Description</th>
 </tr></thead>
 <tr>
  <td rowSpan="3" align="center"><strong>acceptsLanguages*</strong></td>
  <td><em>function((!Array&lt;string&gt; | string)=, ...string): (string | !Array&lt;string&gt; | boolean)</em></td>
 </tr>
 <tr></tr>
 <tr>
  <td>Return accepted languages or best fit based on <code>langs</code>. Given <code>Accept-Language: en;q=0.8, es, pt</code> an array sorted by quality is returned: <code>['es', 'pt', 'en']</code>.</td>
 </tr>
 <tr>
  <td rowSpan="3" align="center"><strong>acceptsEncodings*</strong></td>
  <td><em>function((!Array&lt;string&gt; | string)=, ...string): (string | !Array&lt;string&gt; | boolean)</em></td>
 </tr>
 <tr></tr>
 <tr>
  <td>Return accepted encodings or best fit based on <code>encodings</code>. Given <code>Accept-Encoding: gzip, deflate</code> an array sorted by quality is returned: <code>['gzip', 'deflate']</code>.</td>
 </tr>
 <tr>
  <td rowSpan="3" align="center"><strong>acceptsCharsets*</strong></td>
  <td><em>function((!Array&lt;string&gt; | string)=, ...string): (string | !Array&lt;string&gt; | boolean)</em></td>
 </tr>
 <tr></tr>
 <tr>
  <td>Return accepted charsets or best fit based on <code>charsets</code>. Given <code>Accept-Charset: utf-8, iso-8859-1;q=0.2, utf-7;q=0.5</code> an array sorted by quality is returned: <code>['utf-8', 'utf-7', 'iso-8859-1']</code>.</td>
 </tr>
 <tr>
  <td rowSpan="3" align="center"><strong>accepts*</strong></td>
  <td><em>function((!Array&lt;string&gt; | string)=, ...string): (string | !Array&lt;string&gt; | boolean)</em></td>
 </tr>
 <tr></tr>
 <tr>
  <td>

Check if the given `type(s)` is acceptable, returning the best match when true, otherwise `false`, in which case you should respond with 406 "Not Acceptable".

The `type` value may be a single mime type string such as "application/json", the extension name such as "json" or an array `["json", "html", "text/plain"]`. When a list or array is given the _best_ match, if any is returned. When no types are given as arguments, returns all types accepted by the client in the preference order.

_Examples_:

- Accept: text/html

    ```js
    this.types('html') => "html"
    ```
- Accept: text/＊, application/json

    ```js
    this.types('html') => "html"
    this.types('text/html') => "text/html"
    this.types('json', 'text') => "json"
    this.types('application/json') => "application/json"
    ```
- Accept: text/＊, application/json

    ```js
    this.types('image/png') => false
    this.types('png') => false
    ```
- Accept: text/＊;q=.5, application/json

    ```js
    this.types(['html', 'json']) => "json"
    this.types('html', 'json') => "json"
    ```
- Accept: application/＊;q=0.2, image/jpeg;q=0.8, text/html, text/plain

    ```js
    this.types() => ["text/html", "text/plain",
      "image/jpeg", "application/＊"]
    ```
  </td>
 </tr>
 <tr>
  <td rowSpan="3" align="center"><strong>get*</strong></td>
  <td><em>function(string): string</em></td>
 </tr>
 <tr></tr>
 <tr>
  <td>Return request header. The <code>Referrer</code> header field is special-cased, both <code>Referrer</code> and <code>Referer</code> are interchangeable.

<em>Examples</em>:

```js
this.get('Content-Type') => "text/plain"
this.get('content-type') => "text/plain"
this.get('Something') => undefined
```</td>
 </tr>
 <tr>
  <td rowSpan="3" align="center"><strong>is*</strong></td>
  <td><em>function((!Array&lt;string&gt; | string), ...string): ?(string | boolean)</em></td>
 </tr>
 <tr></tr>
 <tr>
  <td>

Check if the incoming request contains the "Content-Type" header field, and it contains any of the give mime `type`s. If there is no request body, `null` is returned. If there is no content type, `false` is returned. Otherwise, it returns the first `type` that matches.

_Examples_:

- With Content-Type: text/html; charset=utf-8

    ```js
    this.is('html'); // => 'html'
    this.is('text/html'); // => 'text/html'
    this.is('text/*', 'application/json'); // => 'text/html'
    ```
- When Content-Type is application/json

    ```js
    this.is('json', 'urlencoded'); // => 'json'
    this.is('application/json'); // => 'application/json'
    this.is('html', 'application/*'); // => 'application/json'
    this.is('html'); // => false
    ```
  </td>
 </tr>
 <tr>
  <td rowSpan="3" align="center"><strong>querystring*</strong></td>
  <td><em>string</em></td>
 </tr>
 <tr></tr>
 <tr>
  <td>Get/Set query string.</td>
 </tr>
 <tr>
  <td rowSpan="3" align="center"><strong>idempotent*</strong></td>
  <td><em>boolean</em></td>
 </tr>
 <tr></tr>
 <tr>
  <td>Check if the request is idempotent.</td>
 </tr>
 <tr>
  <td rowSpan="3" align="center"><strong>socket*</strong></td>
  <td><em><a href="https://nodejs.org/api/net.html#net<em>class</em>net_socket" title="The socket underlying the request.">net.Socket</a></em></td>
 </tr>
 <tr></tr>
 <tr>
  <td>Return the request socket.</td>
 </tr>
 <tr>
  <td rowSpan="3" align="center"><strong>search*</strong></td>
  <td><em>string</em></td>
 </tr>
 <tr></tr>
 <tr>
  <td>Get the search string. Same as the querystring except it includes the leading ?. Set the search string. Same as <code>response.querystring=</code> but included for ubiquity.</td>
 </tr>
 <tr>
  <td rowSpan="3" align="center"><strong>method*</strong></td>
  <td><em>string</em></td>
 </tr>
 <tr></tr>
 <tr>
  <td>Get/Set request method.</td>
 </tr>
 <tr>
  <td rowSpan="3" align="center"><strong>query*</strong></td>
  <td><em>(!Object | string)</em></td>
 </tr>
 <tr></tr>
 <tr>
  <td>Get parsed query-string. Set query-string as an object.</td>
 </tr>
 <tr>
  <td rowSpan="3" align="center"><strong>path*</strong></td>
  <td><em>string</em></td>
 </tr>
 <tr></tr>
 <tr>
  <td>Get request pathname. Set pathname, retaining the query-string when present.</td>
 </tr>
 <tr>
  <td rowSpan="3" align="center"><strong>url*</strong></td>
  <td><em>string</em></td>
 </tr>
 <tr></tr>
 <tr>
  <td>Get/Set request URL.</td>
 </tr>
 <tr>
  <td rowSpan="3" align="center"><strong>accept*</strong></td>
  <td><em><a href="https://github.com/idiocc/accepts/wiki/Accepts#type-<em>goaaccepts" title="The </em>Accepts<em> API."></em>goa.Accepts</a></em></td>
 </tr>
 <tr></tr>
 <tr>
  <td>Get accept object. Lazily memoized.</td>
 </tr>
 <tr>
  <td rowSpan="3" align="center"><strong>origin*</strong></td>
  <td><em>string</em></td>
 </tr>
 <tr></tr>
 <tr>
  <td>Get origin of URL.</td>
 </tr>
 <tr>
  <td rowSpan="3" align="center"><strong>href*</strong></td>
  <td><em>string</em></td>
 </tr>
 <tr></tr>
 <tr>
  <td>Get full request URL.</td>
 </tr>
 <tr>
  <td rowSpan="3" align="center"><strong>subdomains*</strong></td>
  <td><em>!Array&lt;string&gt;</em></td>
 </tr>
 <tr></tr>
 <tr>
  <td>Return subdomains as an array.
Subdomains are the dot-separated parts of the host before the main domain of the app. By default, the domain of the app is assumed to be the last two parts of the host. This can be changed by setting <code>app.subdomainOffset</code>. For example, if the domain is "tobi.ferrets.example.com":
- If <code>app.subdomainOffset</code> is not set, this.subdomains is <code>["ferrets", "tobi"]</code>.
- If <code>app.subdomainOffset</code> is 3, this.subdomains is <code>["tobi"]</code>.</td>
 </tr>
 <tr>
  <td rowSpan="3" align="center"><strong>protocol*</strong></td>
  <td><em>string</em></td>
 </tr>
 <tr></tr>
 <tr>
  <td>Return the protocol string "http" or "https" when requested with TLS. When the proxy setting is enabled the "X-Forwarded-Proto" header is enabled the "X-Forwarded-Proto" header a reverse proxy that supplies https for you this may be enabled.</td>
 </tr>
 <tr>
  <td rowSpan="3" align="center"><strong>host*</strong></td>
  <td><em>string</em></td>
 </tr>
 <tr></tr>
 <tr>
  <td>Parse the "Host" header field host and support X-Forwarded-Host when a proxy is enabled.</td>
 </tr>
 <tr>
  <td rowSpan="3" align="center"><strong>hostname*</strong></td>
  <td><em>string</em></td>
 </tr>
 <tr></tr>
 <tr>
  <td>Parse the "Host" header field hostname and support X-Forwarded-Host when a proxy is enabled.</td>
 </tr>
 <tr>
  <td rowSpan="3" align="center"><strong>URL*</strong></td>
  <td><em>(<a href="https://nodejs.org/api/url.html#url<em>class</em>url" title="Browser-compatible URL class, implemented by following the <code>WHATWG</code> URL Standard.">url.URL</a> | Object)</em></td>
 </tr>
 <tr></tr>
 <tr>
  <td>Get WHATWG parsed URL object.</td>
 </tr>
 <tr>
  <td rowSpan="3" align="center"><strong>header*</strong></td>
  <td><em>!Object&lt;string, string&gt;</em></td>
 </tr>
 <tr></tr>
 <tr>
  <td>Return request header.</td>
 </tr>
 <tr>
  <td rowSpan="3" align="center"><strong>headers*</strong></td>
  <td><em>!Object&lt;string, string&gt;</em></td>
 </tr>
 <tr></tr>
 <tr>
  <td>Return request header, alias as <code>request.header</code>.</td>
 </tr>
 <tr>
  <td rowSpan="3" align="center"><strong>secure*</strong></td>
  <td><em>boolean</em></td>
 </tr>
 <tr></tr>
 <tr>
  <td>Short-hand for: <code>this.protocol == 'https'</code>.</td>
 </tr>
 <tr>
  <td rowSpan="3" align="center"><strong>stale*</strong></td>
  <td><em>boolean</em></td>
 </tr>
 <tr></tr>
 <tr>
  <td>Check if the request is stale, aka "Last-Modified" and / or the "ETag" for the resource has changed.</td>
 </tr>
 <tr>
  <td rowSpan="3" align="center"><strong>fresh*</strong></td>
  <td><em>boolean</em></td>
 </tr>
 <tr></tr>
 <tr>
  <td>Check if the request is fresh, aka Last-Modified and/or the ETag still match.</td>
 </tr>
 <tr>
  <td rowSpan="3" align="center"><strong>ips*</strong></td>
  <td><em>!Array&lt;string&gt;</em></td>
 </tr>
 <tr></tr>
 <tr>
  <td>When <code>app.proxy</code> is <code>true</code>, parse the "X-Forwarded-For" ip address list. For example if the value were "client, proxy1, proxy2" you would receive the array <code>["client", "proxy1", "proxy2"]</code> where "proxy2" is the furthest down-stream.</td>
 </tr>
 <tr>
  <td rowSpan="3" align="center"><strong>ip*</strong></td>
  <td><em>string</em></td>
 </tr>
 <tr></tr>
 <tr>
  <td>Request remote address. Supports X-Forwarded-For when app.proxy is true.</td>
 </tr>
</table>

The raw request is referenced in the `ctx.req` property.

In addition, there are some properties which are not delegated to the context, and can only be retrieved via the `ctx.request` object.

<strong><a name="type-_goabaserequest">`_goa.BaseRequest`</a> extends <a href="#type-_goacontextdelegatedrequest" title="The request API available via Context.">`_goa.ContextDelegatedRequest`</a></strong>: The additional API not available via Context.
<table>
 <thead><tr>
  <th>Name</th>
  <th>Type &amp; Description</th>
 </tr></thead>
 <tr>
  <td rowSpan="3" align="center">charset</td>
  <td><em>string</em></td>
 </tr>
 <tr></tr>
 <tr>
  <td>Get the charset when present or undefined.</td>
 </tr>
 <tr>
  <td rowSpan="3" align="center"><strong>length*</strong></td>
  <td><em>?number</em></td>
 </tr>
 <tr></tr>
 <tr>
  <td>Return parsed Content-Length when present.</td>
 </tr>
 <tr>
  <td rowSpan="3" align="center">type</td>
  <td><em>string</em></td>
 </tr>
 <tr></tr>
 <tr>
  <td>Return the request mime type void of parameters such as "charset".</td>
 </tr>
</table>

<strong><a name="type-_goarequest">`_goa.Request`</a> extends <a href="#type-_goabaserequest" title="The additional API not available via Context.">`_goa.BaseRequest`</a></strong>: The request object.
<table>
 <thead><tr>
  <th>Name</th>
  <th>Type &amp; Description</th>
 </tr></thead>
 <tr>
  <td rowSpan="3" align="center"><strong>app*</strong></td>
  <td><em><a href="Application#type-<em>goaapplication" title="The application interface.">!</em>goa.Application</a></em></td>
 </tr>
 <tr></tr>
 <tr>
  <td>The reference to the application.</td>
 </tr>
 <tr>
  <td rowSpan="3" align="center"><strong>ctx*</strong></td>
  <td><em><a href="Context#type-<em>goacontext" title="The context object.">!</em>goa.Context</a></em></td>
 </tr>
 <tr></tr>
 <tr>
  <td>The reference to the context instance.</td>
 </tr>
 <tr>
  <td rowSpan="3" align="center"><strong>response*</strong></td>
  <td><em><a href="Response#type-<em>goaresponse" title="The response object.">!</em>goa.Response</a></em></td>
 </tr>
 <tr></tr>
 <tr>
  <td>The reference to the request instance.</td>
 </tr>
 <tr>
  <td rowSpan="3" align="center"><strong>req*</strong></td>
  <td><em><a href="https://nodejs.org/api/http.html#http<em>class</em>http_incomingmessage" title="The first argument to the 'request' event.">!http.IncomingMessage</a></em></td>
 </tr>
 <tr></tr>
 <tr>
  <td>The message from the client.</td>
 </tr>
 <tr>
  <td rowSpan="3" align="center"><strong>res*</strong></td>
  <td><em><a href="https://nodejs.org/api/http.html#http<em>response</em>socket" title="The second parameter to the 'request' event.">!http.ServerResponse</a></em></td>
 </tr>
 <tr></tr>
 <tr>
  <td>The response from the server.</td>
 </tr>
 <tr>
  <td rowSpan="3" align="center">originalUrl</td>
  <td><em>string</em></td>
 </tr>
 <tr></tr>
 <tr>
  <td>The original url set by the <code>parseurl</code> package.</td>
 </tr>
</table>

