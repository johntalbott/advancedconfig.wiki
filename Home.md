# Intro

For the purposes of this demo, the majority of "advanced configurations" are applicable to the Customers and Staff Members sections of the app. Each of those sections has a corresponding JavaScript file that is used for configuration.

1. customerModule.js
2. staffMemberModule.js

# Widget Configurations

### **Menu**

Each top level menu opens a new app section that has its own tabstrip. Once a section is open it will remain available for the entire session. This means there will be no refreshes when switching between sections.
<br>
### **Grids**

Grids have the following configuration options:
<br>
1. doubleClickDefaultRowAction:
    1. true - changes the default row operation from a single click to double click.
    2. false - uses AIM's default single click to execute a row operation<br>
2. restyleRowOperationButtons
    1. true - removes the "button" styling of the row operations to be the button icon
    2. false - uses AIM's default row operation button styling<br>
3. combineOperationButtonsColumn:
    1. true - merges two operation buttons into a single column.
    2. false - uses AIM's default row operation columns
    3. Note: This is limited to grids that have two row operation buttons
4. hideColumnsWithZeroWidth:
    1. true - hides any grid columns that have a width that is empty or set to 0.
    2. false - uses AIM's approach to displaying columns.
5. convertColumnWidthsToPercent:
    1. true - changes the width of columns from an integer to a percentage.
    2. false - uses AIM's approach to sizing columns
    3. Note: This only works for columns that have been set to an integer value without a px or %.
6. cursorPointer:
    1. true - changes the mouse from a "cursor" to a "pointer" when hovering over the grid.
    2. false - uses AIM's default mouse pointer configuration.
7. disableAutoRefreshAfterCRUD:
    1. true - changes AIM's standard auto-refresh so that instead of refreshing the entire grid only the row that changed will be refreshed.
    2. false - uses AIM's standard auto-refresh
8. selectAdjacentRowOnDelete:
    1. true - the previous row is automatically selected after a row is deleted.
    2. false - uses AIM's default approach
    3. Note: This only works for grids that have columns that have disableAutoRefreshAfterCRUD set to false
9. autoScrollToSelectedRowOnDelete:
    1. true - the newly elected row is scrolled into view when a record is deleted.
    2. false - uses AIM's default approach
    3. Note: This only works for grids that have columns that have disableAutoRefreshAfterCRUD set to false

<br>
### Grid Filtering

Grids have the following "row" filter configuration options:
<br>
1. removeSpinnersDecimalsFromNumberFilters:
    1. true - removes the up/down arrows from number filter input
    2. false - uses AIM's default spinners
2. addClearFilterButton:
    1. true - adds a "Clear Filter" button to the upper right of the grid toolbar
    2. false - does not add a "Clear Filter" button
3. clearFiltersIfNoItemsAfterDelete:
    1. true - clears the current filter values if there are no records to display after deleting the last filtered record.
    2. false -filters are not cleared after deleting the last filtered record.
4. addSearchBox:
    1. true - adds a search box to the grid toolbar
    2. false - does not add a search box to the grid toolbar
    3. Note: This doesn't work all very well, but left it in for now.
5. filterFocusColumn:
    1. Sets the filter input of the specified column to have focus when the grid is initially rendered.
    2. If not set, no filter input will have focus when the grid is initially rendered.
    3. Example: filterFocusColumn: "FullName"
6. filterInputs:
    1. Sets the filter input width % for each specified column.
    2. If not set, the input will use the width as specified by AIM
    3. Example:
    `filterInputs: [ {field: "CustomerNumber", width: "127%"},  {field: "FullName", width: "117%"}]`
7. autoCompleteFilters:
    1. The input filter of each specified column will be configured as an "autocomplete" dropdown.
    2. If not set, the filter inputs will use AIM's default configuration.
    3. Example: `autoCompleteFilters: ["FullName", "Address"]`
8. Note: This doesn't work very well (may not work at all), but left it in for now.
disableAutoCompleteFilters:
    1. true - disables the autocomplete functionality of the filter inputs
    2. false - uses AIM's default autocomplete configuration
9. disableAutoCompleteFilters:
    1. true - disables the autocomplete functionality of the filter inputs
    2. false - uses AIM's default autocomplete configuration
10. hasKeywordFilterColumns:
    1. true - converts filter inputs to use a keyword style search.
    2. false - filter inputs are not converted to use a keyword style search
11. keywordFilterColumns:
    1. Sets the filter input of each specified column to use keywords
    2. Example: `keywordFilterColumns: ["FullName", "Address"]`



