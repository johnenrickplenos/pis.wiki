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

## API Configuration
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

## Table Configuration
Table Configuration has two parts: filter setting, column setting
```
tableConfiguration = {
 filterSetting : filterSetting,
 columnSetting : columnSetting,
 with_timestamp://optional, boolean, default:true, Add a timestamp column in the table
}
```
###Filter Setting
Contains a list of objects that will appear in table filter. This objects contains properties of the field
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

###Column Setting
Contains a list of configuration of the header and table rows. The list can be a 1 dimensional or 2 dimensional. 2 Dimensional is used for table where the header has a sub header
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

##Form Configuration
Form configuration has two parts: Form setting, and formInputSetting
###Form Setting
It contains information about the form. So far, it is only used for the title
```javascript
formSetting :{
    title : "Product Detail"
},
```
###Form Input Setting
It is an object which contains the settings of each field in the form. The key of each object is the db_name. A setting doesn't need to have an option but need to have an object. e.g. _db_name = {}_
```
db_name = {[options]}
```

|Key|Default|Type|Description|
|---|---|---|---|
|label|word(db_name)|String|The label of the field|
|placeholder|label|String|The placeholder of the field|
|type|text|String|The type of the field. see [Form Field Types](https://github.com/johnenrickplenos/pis/wiki/Common-Module-Component#field-types)|
|default_value|null or ""|Any|The default value of the field|
|col|12|Int|The column width base on bootstrap grid system|
|col_label|6 or 3|Int|The column width of the label base on bootstrap form group. if col is 6 the default is 6 else default is 3|
|select_option|0|Object| **_Required_** if field type is _select_. [Form Field Types](https://github.com/johnenrickplenos/pis/wiki/Common-Module-Component#field-types)|
|value_changed| |Function| A function called after the field value has changed. It accepts the form values and component instance. Used to modify form value and settings depending on the input|
|form_group_\<group_name\>| |Object| Create a group of form input setting. Use to group or nest fields. See [Form Field Types](https://github.com/johnenrickplenos/pis/wiki/Common-Module-Component#field-types)| 

####Field Types
By default, the types acts the same way as html input. But there are type that has its own behavior

|Type|Value Type|Options|Description|
|---|---|---|---|
|text|String| | See [Field Types](https://github.com/johnenrickplenos/pis/wiki/Field-Types#field-types) |
|number|Int/Float/Double| | See [Filter Types](https://github.com/johnenrickplenos/pis/wiki/Field-Types#field-types)|
|decimal|number| | See [Filter Types](https://github.com/johnenrickplenos/pis/wiki/Field-Types#field-types)|
|checkbox|tinyInt(1)| |A checkbox input|
|checkbox_option|tinyInt(1)|A checkbox in which the label is on the rightside of the checkbox input|
|select|Int| select_option| A select input. Its options should be configured thought select_option|
| | | options| A list of objects that will be use as option in select. The object has two properties: value and text. e.g. `[{value:1, text:Activity}]`|
| | | option_function| A **Function** used two generate the _options_. This function is called everytime the form refreshes. It accepts to arguments: _formInputSetting_ for modifying the form input and the component instance|

####Form Group
Form group is used to group inputs. It accepts most of input setting's options such as `col`. Options are all optional except for **inputSetting**

|Key|Default|Type|Description|
|---|---|---|---|
|col|12|Int|The column width base on bootstrap grid system|
|border_style|None| String|Add a border to the form group. It can be `"all"`, `"x"`(top & bottom), `"y"`(left & right)|
|group_name| | String| The group label that appears in the top border|
|background| |String| The background color of the form group which include its container|
|input_setting| | Object|**Required**. See [Form Input Setting](https://github.com/johnenrickplenos/pis/wiki/Common-Module-Component#form-input-setting)|












