## Advantages of this excel reporting solution.
1. No **#REF!** problem because we do not specify cell ranges instead we use custom formulas.
2. We can do reporting sitting on any PC since we are using relative paths
3. We can **jumble** source data rows and columns because we link source data via strings but not cell addresses and cell ranges.
4. We can **insert** new rows in **between** the existing rows with out worrying about the cell addresses.
5. No need to create **intermediate sheets** since we are creating custom functions to get derived data like instantaneous to time block values. This highly increases the **efficiency** and reduces the memory, **dependencies** on other sheets and scope for mistakes.
6. It is comparatively **easy** to introduce new **changes** into the reports.
7. We used **MVC** approach which reduces data duplication and sheets dependencies.
8. This solution is more **modular** with **scope** for improvement and new data additions.
9. User can **manually** change faulty data, since the sheets with formulas are duplicated and **protected** with password
10. Easy **debugging** since the data of each kind is present in one sheet.
11. Since we created custom functions like NAG_TAB_SEARCH and segregated data of each kind into respective sheets, it is **easy** to create **new reports**.

## Limitations
1. Base file should be open
2. The **sheet names and filenames** cant be changed
3. The header rows and table headers, columns cannot be changed
4. **More sheets** introduced to segregate the types of report data
5. **More sheets** introduced to allow users to change erroneous data without tampering the formulas
6. The **size **of the base data excel file is big due to duplicate sheets that enable user entry of faulty values