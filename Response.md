The response is accessed via `ctx.response` and unlike `ctx.res`, provide lower-level API.

__<a name="type-_goabaseresponse">`_goa.BaseResponse`</a>__: The additional API not available via Context.

|     Name     |                                        Type                                         |                                                                         Description                                                                          |
| ------------ | ----------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| __socket*__  | <em>!net.Socket</em>                                                                | Return the request socket.                                                                                                                                   |
| __header*__  | <em>!Object&lt;string, string&gt;</em>                                              | Return response header (_OutgoingHttpHeaders_).                                                                                                              |
| __headers*__ | <em>!Object&lt;string, string&gt;</em>                                              | Return response header, alias as `response.header` (_OutgoingHttpHeaders_).                                                                                  |
| __is*__      | <em>function((string \| !Array&lt;string&gt;), ...string): (string \| boolean)</em> | Check whether the response is one of the listed types. Pretty much the same as `this.request.is()`.                                                          |
| __get*__     | <em>function(string): string</em>                                                   | Return response header. _Examples_:<li>      `this.get('Content-Type')` =&gt; `"text/plain"`</li><li>      `this.get('content-type')` => `"text/plain"`</li> |

__<a name="type-_goaresponse">`_goa.Response`</a>__: The response object.

|     Name     |              Type              |              Description               |
| ------------ | ------------------------------ | -------------------------------------- |
| __app*__     | <em>!_goa.Application</em>     | The reference to the application.      |
| __ctx*__     | <em>!_goa.Context</em>         | The reference to the context instance. |
| __request*__ | <em>!_goa.Request</em>         | The reference to the request instance. |
| __req*__     | <em>!http.IncomingMessage</em> | The message from the client.           |
| __res*__     | <em>!http.ServerResponse</em>  | The response from the server.          |

