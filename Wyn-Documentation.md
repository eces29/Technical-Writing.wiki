# Document Portal for End Users

1. [Create Report](#create-report)
2. [Sort](#sort)
3. [Auto Merge](#auto-merge)
4. [Group](#group)
5. [Add Parameter](#add-parameter)
6. [Save Report](#save-report)

# Create Report

**Create Report Layout**

1. On the Document Portal, go to **Create (+)>Create Report**.

![](https://cdn.mescius.io/assets/wyn/docs/images/Govern-Data-Resources/create-report.png)

2. Select a template of the report. You can choose a Blank RDL Report, a Blank Page Report, or any other report as template from Categories.

![](https://cdn.mescius.io/assets/wyn/docs/images/Govern-Data-Resources/choose-template.png)

3. Click **Create Report**. 

**Pick a Dataset**

4. From the Data Binding tab on the right, select **RetailDatasource dataset**, which is already available to us, and click **Add**.

![](https://cdn.mescius.io/assets/wyn/docs/images/Govern-Data-Resources/report-adddataset.png)

5. Click **Validate** and then **OK**.

**Create Databound Table**

8. To view fields in the data set, click the drop-down next to the Retailsource dataset and enable **Select Fields**

9. Select the fields required in the table and drag-drop onto the design area.

![](https://cdn.mescius.io/assets/wyn/docs/images/Govern-Data-Resources/selectfields-report.png)

A table with its columns bound to the fields is created. The Header row aboe the details row is automatically filled with labels. 

![](https://cdn.mescius.io/assets/wyn/docs/images/Govern-Data-Resources/databoundtable-report.png)

10. Re-arrange the columns in the table such that it looks like as shown below. 

![](https://cdn.mescius.io/assets/wyn/docs/images/Govern-Data-Resources/re-arrangetable-report.png)

11. We will now add a column after the **Product** field to display the totla price for the products. Click inside the table to display the column handle, and then click the plus sign. It will add a new column to the table. 

![](https://cdn.mescius.io/assets/wyn/docs/images/Govern-Data-Resources/add-column-report.png)

12. Select the details row of the newly added column and set the **Value** field to the following expression: `{[Unit price] * Quantity}`

> `Note: You can change the display format for the total price using the TEXT - Format property. In this example, the TEXT - Format property for the total price is set to 'Currency'.`

13. Then, select the header row of the newly added column and enter and enter the text 'Total Price'. The table will now look as shown below. 

![](https://cdn.mescius.io/assets/wyn/docs/images/Govern-Data-Resources/resultanttable.png)

** Preview**

12. Click **Preview** to view the final output of your report. 

![](https://cdn.mescius.io/assets/wyn/docs/images/Govern-Data-Resources/click-preview-report.png)

The output of your report will look similar to the following. 

![](https://cdn.mescius.io/assets/wyn/docs/images/Govern-Data-Resources/report-preview.png)

13. Exit the preview mode by clicking Back on the left side of the designer. 

# Sort

Let us sort the table data region in alphabetical order of retailer country. 

1. From the adorner on the right side of the table, select **Details Group**.

![](https://cdn.mescius.io/assets/wyn/docs/images/Govern-Data-Resources/tableadorner-select.png)

2. Go to the **Sort Expressions** property, click **Show Items**, and then select **Add Item**. 

3. Click the radio button to display the fields and select the 'Retailer Country' field. By default, the sort order is ascending. You can change the sort order to descending by clicking the descending icon. 

![](https://cdn.mescius.io/assets/wyn/docs/images/Govern-Data-Resources/sort-expression-report.png)

4. Preview the report. 

![](https://cdn.mescius.io/assets/wyn/docs/images/Govern-Data-Resources/table-sort.png)

# Auto Merge

Data in table or tablix data regions can be merged using the **AutoMergeMode** property. The property provides three options - Never, Always, and Restricted. The detail cells with the same data values and with **AutoMergeMode** property set to: 

- Never: are not merged. 
- Always: are merged. 
- Restricted: are merged only if the corresponding cells in previous columns are similarly merged. 

Let us merge the detail cells for similar products for the corresponding similar retailer country. 

1. Select the Product textbox in the Details Group row. 
2. Go to the Properties pane and set **AutoMergeMode** property to 'Restricted'. This merges the cells in the Product column with similar products, provided the country is the same. 

![](https://cdn.mescius.io/assets/wyn/docs/images/Govern-Data-Resources/mergeproperty-product.png)

3. Similarly, select Retailer Country textbox in the Details Group row and set its **AutoMergeMode88 property to 'Always'. 

![](https://cdn.mescius.io/assets/wyn/docs/images/Govern-Data-Resources/mergeproperty-retailercountry.png)

4. Preview the report. 

![](https://cdn.mescius.io/assets/wyn/docs/images/Govern-Data-Resources/table-automerge.png)

# Group

Let us apply grouping to the table to view the details year-wise. We will use the table with sorting applied on the Retailer Country. 

1. Right-click the Table data region to view options in the context menu. 
2. Go to **Group** and **Insert Groups**. 

![](https://cdn.mescius.io/assets/wyn/docs/images/Govern-Data-Resources/addgroup-reoprt.png)

This will add a row group above and below the details row of the table. 

![](https://cdn.mescius.io/assets/wyn/docs/images/Govern-Data-Resources/addgroup-table.png)

3. Select the first text box of the added row gorup and set its value as following, `{Year}`

The table will now look as follows. 

![](https://cdn.mescius.io/assets/wyn/docs/images/Govern-Data-Resources/grouped-table.png)

4. Now, from the adorner on the right side of the Table data region, select **Table1_TableGroup1** row group, and go to the Properties pane. 

![](https://cdn.mescius.io/assets/wyn/docs/images/Govern-Data-Resources/tableadornergroup-select.png)

5. In the **Group Expressions** property, click **Show Items** and then select **Add Item**. 

6. Click the radio button to display the fields and select the **Year** field. 

![](https://cdn.mescius.io/assets/wyn/docs/images/Govern-Data-Resources/select-year.png)

7. Preview the report. It will look similar to the following. 

![](https://cdn.mescius.io/assets/wyn/docs/images/Govern-Data-Resources/table-group.png)

# Add Parameter

Let us add a parameter that prompts the user to select multiple values. The selected parameters will act as a filter for data displayed in the table. 

To add a report parameter that filters the data according to the order metho, 

1. From the top right corner of Designer, click the Data icon. 
2. Click **Add** next to Parameters. A parameter named 'Paremter1' is
 added. 

![](https://cdn.mescius.io/assets/wyn/docs/images/Govern-Data-Resources/add-parameter-data.png)

3. Click Parameter1 to edit parameter properties. 

4. First, set the **Data Type** property to String and then the **Multivalue** property to True. The parameter properties will now look as shown. 

![](https://cdn.mescius.io/assets/wyn/docs/images/Govern-Data-Resources/add-parameter1-data.png)

5. Under the **Available Values** section, select the **Source** as **Form Query** and set the **Data Set Name** property to the added data set, **Value Field** property to 'Order method type', and **LAbel Field** property to 'Order method type'. 

![](https://cdn.mescius.io/assets/wyn/docs/images/Govern-Data-Resources/add-parameter-dataset1.png)

6. You can sort the parameter values using the **Order By** property. The **Order By** dropdown list has the following options as shown below. 

![](https://cdn.mescius.io/assets/wyn/docs/images/Govern-Data-Resources/orderby-new.png)

- **None**: When this option is selected, then the parameter values are sorted in the order determined by a data set query. 
- **Label**: When this option is selected, then the parameter values are ordered according to **Label Field** specified above.
- **Value**: When this option is selected, then the parameter values are ordered according to **Value Field** specified above.

**Sort Direction** 
![](https://cdn.mescius.io/assets/wyn/docs/images/Govern-Data-Resources/sortdirection-icon.png) (Ascending / Descending) toggle button: You can use this toggle button to add the sort direction for **Label Field / Value Field.**

The multivalue parameter is now added. 

To add a filter that renders data according to the user input in the parameter (Parameter1), 

7. Select the table and go to the Properties pane. 
8. Select the **Filters** property and click **Edit**. 
9. In the **Filters** properties, click + Add to specify the filter conditions. 

![](https://cdn.mescius.io/assets/wyn/docs/images/Govern-Data-Resources/add-filter-report.png)

10. Click the radio button next to **FilterExpression** to display the fields and select 'Order method type'. 

![](https://cdn.mescius.io/assets/wyn/docs/images/Govern-Data-Resources/filterexpressionvalue.png)

11. Click the drop-down next to **Operator** and select 'ln'. 

![](https://cdn.mescius.io/assets/wyn/docs/images/Govern-Data-Resources/filteroperator.png)

12. Click the radio button next to **Filter Values** and select 'Parameter1' from the list. 

![](https://cdn.mescius.io/assets/wyn/docs/images/Govern-Data-Resources/filtervalue-reportt.png)

The filters properties should now look as below. 

![](https://cdn.mescius.io/assets/wyn/docs/images/Govern-Data-Resources/filterreport-data.png)

The filter on the table data region is now added. 

13. Preview the report to view the final output. 

The following image displays the report with order method types (parameters) selected as Telephone, Web, and Fax. 

![](https://cdn.mescius.io/assets/wyn/docs/images/Govern-Data-Resources/report-multivalueparameters.png)

# Save Report

Finally, click the **Save** button on the Menu Bar to save the report. Enter the report name in the **Save (As)** dialog box, and then again click the **Save** button. By default, the report is saved under the 'No Category' section of the Document Portal.

![](https://cdn.mescius.io/assets/wyn/docs/images/Govern-Data-Resources/save-dialog.png)

You can also do the following things when saving the report.

- **Comment** - Add comments for additional information.
- **Category** - Assign a category to the report that makes it easier to navigate on the portal. This option is visible only when the **Allow user to set categories** property is set to **True** in the Admin portal->Configuration->WynReports Settings->[Designer Settings](https://wyn.mescius.com/docs/administration-guide/Configuration-Settings/WynReports-Settings/Designer-Settings), under **Save As Dialog** section. For more information, please see the [Assign Categories](https://wyn.mescius.com/docs/user-guide/Document-Portal-for-End-Users/Assign-Categories) article.
 - **Commands** -Manage the commands that appear on the toolbar when you preview a report. For example, Navigation, Refresh, Refresh Cache, History, Mouse Mode, Zoom, Full Screen, etc.
- **Permissions** - Select the role/organization with whom you want to share the report and then assign the role/organization the desired permissions to read, read or write, execute, or fully control the report.
In case, the selected role/organization does not have sufficient permissions on the referenced document to perform the action. You can apply the minimum needed permissions to make sure users can preview the report normally. For more information, please see the [Share a Document](https://wyn.mescius.com/docs/user-guide/View-Manage-Documents/Share-Document) article.
- **Save As Template** - Choose whether to save the report as a template and later use it as the basis for the new report. This option is visible only when the **Allow user to save report as template** property is set to True in the Admin portal->Configuration Settings->WynReports Settings->[Designer Settings](https://wyn.mescius.com/docs/administration-guide/Configuration-Settings/WynReports-Settings/Designer-Settings), under **Save As Dialog** section. For more information, see the [Create Custom Report Template](https://wyn.mescius.com/docs/user-guide/Working-with-Reports/Report-Templates/Create-Custom-Report-Template) article.