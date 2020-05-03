In responsive table, if the mode is *SingleSelect*, then we can select a line containing the *sCompareContent* on the line.

* *sIdControl* : id of a *sap.m.table* where the mode is *SingleSelect*. Not escaped
* *sCompareContent* : a string which should be contained somewhere in the table rows

[[img/selectUI5.gif]]

## Example
```js
describe('Delete package', () => {
      it('Select package to delete', () => {
            cy.selectUI5FETableLine('idMyTable, 'Package name')
      })
})
```