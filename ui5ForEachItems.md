Iterate to each rows of an *items* aggregation.

* *sIdControl* id of the control which contains aggregation **items** e.g. sap.m.table
* *fnCallback* method which is call for each items found

## Example

[[img/tableUI5.png]]

```js
describe("Verify the period state", () => {
    it("Load the applcation", () => {
        cy.ui5Login()
    })

    it('Add a test period for 1999', () => {
        cy.ui5ForEachItems("#__table0", (item) => {
            let oCtxt = item.getBindingContext();
            let oData = oCtxt.getObject();

            if (oData.Year === '2016') {
              // Do something
            }
        })
    })
})
```