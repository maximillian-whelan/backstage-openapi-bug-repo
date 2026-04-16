# Bug Recreation Repository

This is a test repo to illustrate a bug found with @Backstage/repo-tools.
The bug is that there is no dedupe of response errors in openapi spec generation 


To view bug: 
- Go to plugins/test-backend/src/schema/openapi/generated/apis/Api.server.ts


To recreate bug, pull repo and run commands:
- cd plugins/test-backend
- yarn openapi 
- View issue: plugins/test-backend/src/schema/openapi/generated/apis/Api.server.ts
