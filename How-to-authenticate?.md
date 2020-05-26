When you run your test you should use a test user with its password. How to manage it?

## Directly with CyPress
```js
under construction...
```

## With ui5 server
To handle the authentication process in localhost architecture, we can use the property **auth* in *ui5 serve*. 

In the *ui5.yaml* file, add the following:
```yaml
server:
  customMiddleware:
  - name: ui5-middleware-proxy-basicauth
    afterMiddleware: compression
    mountPath: /sap
    configuration:
      baseUri: http://myserver:8000
```

In the file *.env*:
```yaml
PROXY_USERNAME=********
PROXY_PASSWORD=********
```