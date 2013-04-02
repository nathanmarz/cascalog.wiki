# Cascading Flow visualization

Cascading offers functionality to visualize a flow [[documentation](http://docs.cascading.org/cascading/2.0/userguide/htmlsingle/#N21DE9)]. A flow is what is being run when you call `?-` or `?<-` in Cascalog.

A simple cascalog query like this:

```clojure
(?- (stdout) (<- [?a ?b] ([[1 2]] ?a ?b)))
```

Can be turned into [DOT](http://en.wikipedia.org/wiki/DOT_language) output:

Since https://github.com/nathanmarz/cascalog/commit/0de9b1a8629f92128c67f62f283c1fe6ef5b0e4d
```clojure
(explain "cascading.dot" (<- [?a ?b] ([[1 2]] ?a ?b)))
```

otherwise:

```clojure
(.writeDOT (compile-flow (stdout) (<- [?a ?b] ([[1 2]] ?a ?b))) "cascading.dot")
```

The `cascading.dot` file can be turned into an image on the command line:
```bash
dot -Tpng cascading.dot  -o cascading.png && open cascading.png
```
![Flow visualziation](http://oi45.tinypic.com/347fslu.jpg)