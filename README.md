# arm092/http

Requires Ghi 1.0.0.

```sh
mojave add arm092/http https://github.com/arm092/ghi-http.git v0.1.1
```

Run `mojave install` and `ghi test -v .` in the package directory.

```ghi
import arm092.http.Router
import arm092.http
import nethttp "go:net/http"

router := new Router()
api := router.group("/api")
api.get("/users/{id}", func(w nethttp.ResponseWriter, r *nethttp.Request) {
    http.JSON(w, 200, map[string]string{"id": r.PathValue("id")})
})
api.post("/users", func(w nethttp.ResponseWriter, r *nethttp.Request) {
    var input struct { Name string }
    http.Decode(w, r, &input, 4096)
    http.JSON(w, 201, input)
})
server := &nethttp.Server{Addr: "127.0.0.1:8080", Handler: router.handler()}
server.ListenAndServe()
```

Routes follow net/http ServeMux patterns, including GET matching HEAD, trailing
slash subtrees and standard 404/405 responses. Conflicting patterns panic at
registration. Use get, post, put, patch, delete, head, options or handle(method,
path, action). Group prefixes start with / and omit the trailing slash.

use(func(nethttp.Handler) nethttp.Handler) adds middleware for subsequent routes.
Groups share the mux and copy the middleware list at creation. First registered
runs outermost. Finish registration before serving.

Decode accepts a single JSON value, rejects unknown struct fields and defaults
to a 1 MiB limit. RequestError thrown by the route action becomes a JSON error
(400 for malformed input, 413 for size). Decode before writing any response.
Handle application errors separately. JSON marshals before sending headers.

Requires Mojave 1.0.0 and a compiler embedding Mojave 1.0.0 for named libraries.
