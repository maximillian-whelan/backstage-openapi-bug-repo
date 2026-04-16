# Bug Recreation Repository

This is a test repo to illustrate a bug found with @Backstage/repo-tools.
The bug is that there is no dedupe of response errors in openapi spec generation 

TLDR: 
It generates incorrectly: 

```
`export type ExampleGet = {
  response: ExampleResponse | GenericError | GenericError;
};
```

Should generate: 

```
`export type ExampleGet = {
  response: ExampleResponse | GenericError; 
};
```

To view bug: 
- Go to plugins/test-backend/src/schema/openapi/generated/apis/Api.server.ts


## Recreation

To recreate bug, pull repo and run commands:
- cd plugins/test-backend
- yarn openapi 
- View issue: plugins/test-backend/src/schema/openapi/generated/apis/Api.server.ts
