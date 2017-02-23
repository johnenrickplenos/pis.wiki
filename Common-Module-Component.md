# Common Module Component #

Common Module Component is a component that commonly used in different modules. It component groups the **Table Component** and **Form Component**. It handles the communication between this two components.

# How to use
The component accepts an object that contains its configuration

`<common-module-component :config="commonFormConfig" ></common-module-component>`

The configuration can be broken into three parts: **_api configuration, table configuration, and form configuration_**.
```javascript
commonFormConfig = {
    api : apiConfiguration,
    tableConfig : tableConfiguration,
    formConfig : formConfiguration
}
```

### API Configuration
API configuration accepts a value of a _string_ or an _object_.  
  
**String** - this value should be the name of the API controller
```
commonFormConfig = {
    api : "product",
    ...
```
  
**Object** - this value should contain an object that has a link to the create, retrieve, update, and delete. This is only used in special cases
  
```
commonFormConfig = {
    api : {
        create : "api/product/create",
        retrieve : "api/product/retrieve",
        update : "api/product/update",
        delete : "api/product/delete",
    },
    ...
```

### Table Configuration
Table Configuration has two parts: filter setting, column setting
```
tableConfiguration = {
 filterSetting : filterSetting,
 columnSetting : columnSetting,
 with_timestamp://optional, boolean, default:true, Add a timestamp column in the table
}
```

**Filter Setting** - contains a list of objects that will appear in table filter. This objects contains properties of the field
```
filterSetting : [{
    name : , //name of the filter, this is also the name of the database column if db_name is not specified
    [options],
}]
```

|Key|Required|Default|Type|Details|
|---|---|---|---|---|
|db_name|No|undescore(name)|String|The name associated with the actual database column name. Use "." to indicate which table. e.g. _unit.code_|
|type|No|text|String|The type of data it contains. The field will behave base on the type. See [Field Types](https://github.com/johnenrickplenos/pis/wiki/Field-Types)|

***Column Setting*** - contains a list of configuration of the header and table rows. The list can be a 1 dimensional or 2 dimensional. 2 Dimensional is used for table where the header has a sub header
```
columnSetting : [
  {
    name : "Code"
  },
]

or
columnSetting : [
  [
    {
      name : "Code"
    },
  ],
  [
    {
      name:"sub"
    }
  ]
]

```

|Key|Required|Default|Type|Description|
|---|---|---|---|---|
|name|Yes| |String|The name of the column. It is also the db_name if db_name is not specified|
|db_name|No| underscore(name)|String| The column name in database. Use "." to indicate table. e.g. table_name.column_name|
|type|No|Text|String|The field type of the table row data. See [Field Types](https://github.com/johnenrickplenos/pis/wiki/Field-Types)|
|rowspan|No|2|Int| The rowspan of a table header. If this header has a subheader, use the value 1.|
|colspan|No|1|Int| The colspan of a table header. If the header has a subheader, use a value that correspond to the number of it subheader.|
|value_function|No| |Function| This function is called if the column value is calculated. It accepts an object which contains the value of the whole **_row_**. The function must return the calculated value|

**_How does table header that has sub header being rendered?_**  
Each column settings of the first list will be appended with its settings to the first row of `<thead>`. Another `<tr>` will be created in the `<thead>` for the row of sub headers. Since the default rowspan is 2, a gap(conceptually) will be created on main header in which the sub header will fill up during its loop. In colspan, the gap will stretch out if the colspan of main header is greated than 1 which can be fill up by multiple sub header.










