**Data Forms** are dynamic UI components which account for the majority of development productivity optimizations on the Solution Forms platform. Data Forms are typically created using the *Form Designer*, from which users can define the data being collected through the form's fields collection. Data Forms are dynamically rendered for data entry, also known as _"Live Mode"_, by the Dynamic Form Generator UI component using a JSON configuration object which is output by the Form Designer.

# Members
## Components
Data Forms can utilize custom fields by registering the customization's require path. In the JSON configuration, this is serialized as an array of strings on a `components` member.

```
{
  components: ['tenants/tenant-1/my-custom-field' /*, ... */]
}
```

## Data Source
The Data Source member is used to match the Form to a known data source. It is possible for multiple forms to reference the same data source. For instance, you might have a standard form and an admin form which shows additional data/fields. 

> There is currently no real benefit to this however, the Data Source objects will likely define a "schema" for the data type.

## Description
An optional description of the purpose of the form to be displayed to users for clarification.

## Fields
At runtime, a collection of `form-field` instances ([source](https://github.com/Solutionhead/SolutionForms/tree/master/src/SolutionForms.Client.Mvc/App/components/form-field)). These define the field's label text (`displayName`), the name of the member to export (`exportName`), and the [Field Control](https://github.com/Solutionhead/SolutionForms/wiki/Field-Controls) type to render (`inputType`) among other display options.

## Form Type
The *Form Type* tells the Dynamic Form Generator which container to render the form within. Container types are found at `~/App/components/form-containers`.

## ID
The unique ID of the form. This value will be referenced in the URL while in "Live Mode" such as `https://mytenant.solutionforms.com/forms/my-form`. 

## LinkOnHomePage
When `true` or _truthy_, the form will be linked from the home page. This is useful for preventing links to sub-forms in the navigation menu.

## Plugins
Framework plugins which provide handlers for form events. In the configuration JSON, this is represented by an array of strings which reference the included plugins by name. Plugins are located at `~/App/plugins`. By default, the following plugins are included on all new forms:

* `initializeFormValuesPlugin` - retrieves from data from database (using the `getDataFromLocalStorePlugin` plugin) and sets field values accordingly.
* `saveToLocalDocumentStorePlugin` - saves the current values to the local document store

**Example JSON Configuration**
```
{
  plugins: ['initializeFormValuesPlugin', 'saveToLocalDocumentStorePlugin']
}
```

##Title
The form's title to be used in navigation menus and as page title in Live Mode.