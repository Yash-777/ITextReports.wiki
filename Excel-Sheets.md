#### [Data validation](https://support.microsoft.com/en-us/office/apply-data-validation-to-cells-29fecbcc-d1b9-42c1-9d76-eff3ce5f7249) `Drop Down List`<sup>[Excel Demy](https://www.exceldemy.com/excel-data-validation-drop-down-list/?utm_source=chatgpt.com), [Excel Jet](https://exceljet.net/articles/excel-data-validation-guide?utm_source=chatgpt.com) </sup>

| 📝 Steps to Create a `Drop-Down List` for a `Cell` or `Range` |  📘 Range for Statuses |
| :-- | :-- |
| <ol><li>Select the Cells:<ul><li>Highlight the cells where you want the drop-down list to appear.​</ul><li>Open Data Validation:<ul><li>Navigate to the **Data** tab on the ribbon.<li>Click on **Data Validation** in the **Data Tools** group.​</ul><li>Configure the Drop-Down List:<ul><li>In the Data Validation dialog box: Under the **`Settings`** tab,<ul><li>select **List** from the **Allow dropdown.**<li>In the **Source** field, <br/>enter your list items **separated by commas** <br/>(e.g., Option 1, Option 2, Option 3) <br/>(e.g., To Do, In Progress, Done, etc.) <br/>**or** <br/>select a range of cells that contain the list items.</ul></ul><li>Finalize:<ul><li>Click **OK** to apply the drop-down list to the selected cells.</ul></ol> | ![image](https://github.com/user-attachments/assets/cd1052a9-3078-4731-8492-54d677b2dc9c) |


---

#### [Format Painter](https://www.excel-easy.com/examples/format-painter.html)

The Format Painter copies formatting from one place and applies it to another.

| Steps | Image |
| :-- | :--: |
| 1. Select the cell.<br />2. Double-Click the Format Painter Icon. Note: This will keep the paint brush next to your cursor:<br />3. Click every cell you want to copy the format to.<br />4. When finished, click the Format Painter icon again or hit ESC to remove the paint brush from your cursor. | ![](https://www.excel-easy.com/examples/images/format-painter/click-format-painter.png) |

#### [Freeze panes to lock rows and columns](https://support.microsoft.com/en-us/office/freeze-panes-to-lock-rows-and-columns-dab2ffc9-020d-4026-8121-67dd25f2508f)

To keep an area of a worksheet visible while you scroll to another area of the worksheet, go to the View tab, where you can Freeze Panes to lock specific rows and columns in place, or you can Split panes to create separate windows of the same worksheet.

| Steps | Image |
| :-- | :--: |
| * Select the cell below the rows and to the right of the columns you want to keep visible when you scroll.<br />* Select `View > Freeze Panes > Freeze Panes`. | ![](https://support.content.office.net/en-us/media/f869675c-37c2-4140-9d9f-194478d3bd58.png) |


> [Filter for unique values or remove duplicate values](https://support.microsoft.com/en-us/office/filter-for-unique-values-or-remove-duplicate-values-ccf664b0-81d6-449b-bbe1-8daaec1e83c2)

----

#### Generate A [List Of Sheet Names](https://www.howtoexcel.org/tips-and-tricks/how-to-generate-a-list-of-sheet-names-from-a-workbook-without-vba/) From A Workbook

| Create our named function | Formula |
| :-- | :-- |
| Go to the Formulas tab. Press the Define Name button. | In a sheet within the workbook enter the numbers 1,2,3,etc… into column A starting at row 2 and then in cell B2 enter the following formula and copy and paste it down the column until you have a list of all your sheet names. |
| `=REPLACE(GET.WORKBOOK(1),1,FIND("]",GET.WORKBOOK(1)),"")` | `=INDEX(SheetNames,A2)` |
| ![](https://cdn-5a6cb102f911c811e474f1cd.closte.com/wp-content/uploads/2016/12/Step-002-How-To-Generate-A-List-Of-Sheet-Names-From-A-Workbook-Without-VBA.png) | ![](https://cdn-5a6cb102f911c811e474f1cd.closte.com/wp-content/uploads/2016/12/Step-003-How-To-Generate-A-List-Of-Sheet-Names-From-A-Workbook-Without-VBA.png) |



