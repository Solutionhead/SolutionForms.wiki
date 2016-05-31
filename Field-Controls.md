# Description
*Field Controls* are UI elements which are used for input and display of data. Field Controls are JS modules which define an HTML template, a view model, a configuration preview HTML template, and a configuration model. The HTML template and view model are used by the Dynamic Form Generator and the configuration preview HTML template and model are used by the Form Designer. Ultimately, the HTML template and view model members are used to create a Knockout Component.

The Solution Forms platform shall define and maintain a core set of Field Controls. This is an area to which we can hope to elicit contributions from the developer community in the future.

# Requirements
## Module Exports
The Field Control Module must export the following members:

* `viewModel` - a function which accepts a `params` argument and returns the [view model](#view-model).
* `template` - HTML markup to be used as the template or an object with a member `require` where the value is a string containing a path to the template's location.
* `name` - the name which will be used to identify the control in the Form Designer. 
* `component-name` - The name which will be used by the platform to register the component. *Note: it is essential to the platform that this value is unique but this value is not exposed to the users except through the rendered source. Therefore, we may want to consider having this value be systematically assigned in the future. 

> Currently, the Form Designer expects to find a configuration view model based on the convention `.\[component-name]-config`. The designer will error if the file is missing.

# View Model
## Base 
For simplicity, a base object is provided which handles the requirements of the Form Designer. It is recommended that all field controls extend on this base object as seen in the example below. 

**Example**

```
var base = require('controls/basicEntryField');

function MyFieldControl(params) {
  // ensure the function is called with the `new` keyword
  if (!(this instanceof MyFieldControl)) { return new MyFieldControl(params); }

  var self = base.call(this, params, true);
  // other members as needed by the field control
  return self;
}
MyFieldControl.prototype = base.prototype;
// other prototype members, when needed, should be defined after setting the prototype
```

There are 3 important requirements to note:

1. We're using the `Function.prototype.call` rather than calling the function directly so that we can maintain the `thisArg`. 
2. We're passing the third argument `true` to indicate to the base that it is being used as a base in order to prevent premature setting of the `params.context` object. 
3. We set the prototype from the base object.

> Note: This is one aspect of the API which I would like to see simplified to a single requirement.

### Validation
The `basicEntryField` base object also provides validation setup. This is function converts the validation settings found in the field's configuration JSON into ko.validation extenders. Currently, custom validators are not supported but that is likely to change in the future.

# Component Registration
> Currently, there is a good deal of ambiguity component registration. First, this is where `~app/fieldTypes.js` is introduced. Initially, this script was used to register components and expose the "known" set of field controls. In the latest controls introduced, the KO components are registered by their view models. Ultimately, I'd like to see the `fieldTypes` module be replaced by something more dynamic; a module loader, perhaps.

In order for the Field Control to be accessible to the Form Designer and the Data Form Live views, the control must:

1. Register Knockout components for live and designer display modes
2. Be included in the exported object in `~app/fieldTypes.js`