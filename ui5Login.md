Enable to visit a launchpad locally or on a remote server and then navigate to the target mapping. The user/pass should be set to avoid a login browser popup. After loading, we store the connection coocky.

* *Target mapping* : should be set in the env variable (ui5.targetMapping)
* *user* : by default see the env variable (ui5.auth.user), can be overwrite
* *pass* : by default see the env variable (ui5.auth.pass), can be overwrite
* *sUrl* : by default see the env variable (ui5.flpURL), can be overwrite

## Example

```js
describe("Verify the period state", () => {
    it("Load the applcation", () => {
        cy.ui5Login()
    })
})