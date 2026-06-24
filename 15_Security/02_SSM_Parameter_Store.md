# SSM Parameter Store

Secure storage for configuration data and secrets using AWS Systems Manager Parameter Store.

Integration with KMS

Can have a hierarchy of parameters using path-like naming conventions:

```text
/my-app
  /db
    /username
    /password
  /api
    /key
```
