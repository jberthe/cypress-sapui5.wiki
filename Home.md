# CyPress for SAPui5
## Description
This is an non-official add-onn for CyPRess which give the capabilities to manage UI5 control easily.

I will put in it as much as functions to help the use of CyPress dealing with SAPui5 world.

Please fill free to participate and contribute to that project.

## Installation

> npm install cypress-sapui5 --dev-install

- Add the following in the *cypress.json* 

```json
    "env" : {
        "ui5" : {
            "auth" : {
                    "user" : "****",
                    "pass" : "****"
            },
            "serviceURL" : "http://localhost:8080/sap/opu/odata/**/**/",
            "flpURL" : "http://localhost:8080/test/flpSandbox.html?sap-language=FR",
            "targetMapping" : "objSem-action",
            "sap_sid" : "S01",
            "sap_client" : "100"
        }
    }
```
The *auth* section is not mandatory if you correctly configured the middleware proxy, [see this documentation](https://github.com/jberthe/cypress-sapui5/wiki/How-to-authenticate%3F)

Add the import/require in the CypRess *support/index.js* file:

```js
    require('cypress-wait-until')
    require('cypress-sapui5')
```

Be sure that in your *package.json* in *devDependencies* you have:

```json
    ...,
    "cypress-wait-until": "^1.6.1",
    "cypress-sapui5": "^1.0.2"
    ...
```
## Commands
* [ui5Login](https://github.com/jberthe/cypress-sapui5/wiki/ui5Login)
* [ui5BasicAuth](https://github.com/jberthe/cypress-sapui5/wiki/ui5BasicAuth)
* [ui5WaitBusy](https://github.com/jberthe/cypress-sapui5/wiki/ui5WaitBusy)
* [ui5SelectTableLine](https://github.com/jberthe/cypress-sapui5/wiki/ui5SelectTableLine)
* [ui5SelectComboBoxKey](https://github.com/jberthe/cypress-sapui5/wiki/ui5SelectComboBoxKey)
* [ui5ForEachItems](https://github.com/jberthe/cypress-sapui5/wiki/ui5ForEachItems)