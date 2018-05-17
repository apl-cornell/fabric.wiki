Fabric provides the ability to run _remote calls_ where the method is executed on a different worker.

In Fabric, this is done by simply calling the method with an additional worker passed before the argument list like so:
```
obj.mthd@wrkr(arg1,arg2);
```
where the variable `obj` is a Fabric object and `wrkr` is a [RemoteWorker](https://github.com/apl-cornell/fabric/blob/master/src/signatures/fabric/fabric/worker/RemoteWorker.fab), which can be retrieved by name through the [FabricWorker](https://github.com/apl-cornell/fabric/blob/master/src/signatures/fabric/fabric/worker/FabricWorker.fab).

When the remote call is compiled, the compiler introduces appropriate security checks both on the caller and callee to ensure that the call is information flow secure.

The caller will wait until the call completes and returns a result if the method has a non-`void` return type.  If the call is run within the context of a transaction, `wrkr` will act as a cohort during the [commit protocol](Commit-Protocol) for the calling worker for preparing any reads and writes performed during the call.

# Using remote calls in FabIL
TODO