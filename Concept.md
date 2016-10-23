The idea behind interceptors is to execute some code _every_ time an HTTP request is done. This is mainly needed for Authorization and Authentication methods (like setting the Auth header for an API), but they can be used for anything: Append the server URL on each call, log all request for analytics, provide mock data, or even show a loading spinner when there's some request going on.

The way this implementation is made makes it easy to understand all the interceptors like they are in a pipeline: They will get called in order, first getting the request that's about to be sent (and modifiying the request if needed), and then getting the response (again, modifying it if needed):
![concept image](http://i4.imgbus.com/doimg/dc9oemfmbo8n9f3.gif)

Also, each Interceptor is capable of cancel the request, preventing it from reaching the server, and giving back a _fake_ server response. When one interceptor cancels the request, he's inmediately called with a _cancelled_ response and he is able to edit that response to the _fake_ one. All the interceptors _next_ to the one that cancelled the request won't ever see that request, while the interceptors _previous_ will get the _fake_ request back.

This makes it easy to think of each Interceptor of a black box, where each one only has one job. You can then reorder them in the way that makes more sense for your app.