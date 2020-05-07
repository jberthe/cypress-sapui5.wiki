When you run your test you should use a test user with its password. How to manage it?

## Directly with CyPress
```js

```

## With ui5 server
To handle the authentication process in localhost architecture, we can use the property **auth* in *ui5 serve*. 

In the *ui5.yaml* file, add the following :
```yaml
server:
  customMiddleware:
  - name: ui5-middleware-simpleproxy
    afterMiddleware: compression
    mountPath: [ /sap/opu/odata, /resources, /test-resources ]
    configuration:
      baseUri: http://myserver:8000
      ui5Uri: https://sapui5.hana.ondemand.com
      ui5Version: 1.60.17
      auth: "user:pass"
```