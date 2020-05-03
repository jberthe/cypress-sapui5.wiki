Select the corresponding *key* of the combobox.

* *sIdControl*: id of the *sap.m.ComboBox*
* *sKey* : key you want to select

## Example
```js
it('Select a key on the combobox', () => {
            cy.ui5SelectComboBoxKey('idOfMyCombobox', 'keyOfTheCombo')
}
```