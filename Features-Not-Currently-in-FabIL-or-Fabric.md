There are a few features that new Fabric and FabIL programmers sometimes expect the languages to have due to their similarities with Java or Jif but are not part of the languages.

Note that the languages are constantly being improved upon and we would like to incorporate modern features from other languages that programmers rely on, where possible.  Thus, you might find that these features are eventually added into Fabric and FabIL.

Below are some common missing features to be aware of:
* Enums
* Annotations
* Functional notation, eg. `() -> 22` in place of `new Callable<Integer> { @Override public Integer call() { return 22; } }`
* Default methods in interfaces.
* Const arrays as in [Jif](https://github.com/apl-cornell/jif/) (See issue [#1](https://github.com/apl-cornell/fabric/issues/1))
* Generics (outside of associated label and principal types)
* Update assignment operators for Fabric object fields, eg. `+=` (See issue [#5](https://github.com/apl-cornell/fabric/issues/5))
