Is used to store the connection coockie which is clear after navigation.

* *user* : by default see the env variable (ui5.auth.user), can be overwrite
* *pass* : by default see the env variable (ui5.auth.pass), can be overwrite
* *serviceURL* : by default see the env variable (ui5.serviceURL), can be overwrite 

The cooky is build like this *SAP_SESSIONID_\<SID\>_\<CLIENT\>* the both are stored in the env variable : *ui5.sap_sid* and *ui5.sap_client*.

## Example
```js
describe('Create a new Software component', () => {
    before(() => {
        cy.ui5login()
    })

    beforeEach(() => {
        cy.ui5BasicAuth()
    })
    ...
})
```

> In some case (e.g. Fiori Elements) we have to call in background a service which have to store the login coocky for BasciAuthentication.