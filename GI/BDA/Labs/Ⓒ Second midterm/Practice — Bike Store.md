## Database

Install the required Entity Framework Core packages:

```
Microsoft.EntityFrameworkCore.SqlServer
Microsoft.EntityFrameworkCore.Tools
```

Generate the entity classes using the following command:

```
Scaffold-DbContext "Data Source=bit.uni-corvinus.hu;Initial Catalog=se_bikestore;User ID=hallgato;Password=Password123;Encrypt=False;Trust Server Certificate=True" Microsoft.EntityFrameworkCore.SqlServer -OutputDir Models
```

![se_bikestore](se_bikestore.png)
## Required Tables

#### `stores` → `stocks` ← `products`

The application manages store inventories.

![image-20221108213014223](zh_bikestore_ui.png)
## Tasks

① Create the project and generate the entity classes based on the information provided above.

② Implement the user interface shown in the figure.

③ Display the records from the `stores` table in the left `ListBox`. Implement filtering, and display the value of the `store_name` field for each item.

④ Display the records from the `products` table in the right `ListBox`. Display the value of the `product_name` field for each item. Filtering is not required here, but you may implement it if you wish.

⑤ Create the following class, which will serve as the data source for the grid:

```
public class DetailedStockItem
{
    public int StoreId { get; set; }
    public int ProductId { get; set; }
    public string? ProductName { get; set; }
    public int? Quantity { get; set; }
}
```

⑥ Use the grid's design-time data source configuration to add the previously created `DetailedStockItem` class as a data-bound data source. Then set it as the grid's data source.

⑦ When a store is selected in the left-hand list, display the associated `Stock` records belonging to the selected `Models.Store` as `DetailedStockItem` objects. Use a `BindingSource` for data binding.

⑧ Clicking the `+` button should add a new `Models.Stock` object to the `context.Stocks` collection. Read the quantity from the text box. After saving the changes to the database, reload the records displayed in the grid.

_Note: The_ `_Stock_` _table has a composite primary key._

⑨ Clicking the `-` button should delete the selected item.

Ⓐ Add a button to the form that opens another form. This form should allow users to manage the table containing the products using a data-bound grid. Saving changes must also be supported.

Ⓑ The brand and category (foreign key fields) must be selectable using drop-down lists.# Midterm Exam 2a — Bike Store

Ⓒ Export bikes to CSV using a SaveFileDialog!

Ⓓ Export bikes to Excel using a SaveFileDialog!

