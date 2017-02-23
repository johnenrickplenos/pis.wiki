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




