External dependencies are passed to the factory as function parameters. Parameter names represent the abstract dependency, not the concrete, so parameter names should not use any concrete name spaces. This promotes code decoupling (discussed in layer 2).

###### Good
```javascript
function _Factory(fileLoader, db_conn_mySql) {

}
```

###### Not So Good
```javascript
function _Factory(TruJS_fs_fileLoader, TruJS_db_conn_mySql) {

}
```