# Usage

## <a name="overview"></a>Overview
View Manager enhances the existing Backbone.View classs with a simple API without altering its' existing behavior.  To this point there are two significant aspects of the plugin important to understand.

* [Rendering](#rendering)
* [Subviews](#subviews)
* [Life Cycle](#lifecycle)

## <a name="rendering"></a>Rendering
View Manager provides an implementation of the render function that isn't provided by default in Backbone.  View Manager mostly provides this implementation as a way to remove boilerplate code.  The additional features of the plugin can be used even if you elect to override the provided rendering implementation.  However, it is likely you will find the benefits of its render implementation to be useful.  The benefits include:

### Templating
If you assign a template function to the view, View Manager will use the template function to establish the DOM for the view. For example:
```
Backbone.View.extend({
  template: JST['templates/index.ejs'],
  ...
});
```
View Manager doesn't handle the loading of the template or make any assumptions on how the template is loaded.  It does require that the template is defined as a function.  It is recommend that you use a template system that is pre-compiled.

### Removing the div wrapper
By default Backbone wraps all views with a div tag. This can cause confusion and create unexpected DOM elements.  Backbone's solution to this problem requires elements of the template being defined in the view code.  In many situations this solution isn't desirable.

This can be avoided by setting the attachToTemplate option to true on a view to automatically attach the outer tag of the view to the top level tag of the template.  Keeping all the DOM definition in the template.  For example:
```
Backbone.View.extend({
  template: JST['templates/index.ejs'],
  attachToTemplate: true,
  ...
});
```
If you want to set this value globally you can do something like this:
```
Backbone.View.prototype.attachToTemplate = true;
```
### Serializing View Data
In Backbone there are many ways to hidrate a view with data.  ViewManager promotes the use of a serializeData function as good approach to clearly defining the required data structure required by the template.

By implementing a serializeData function in a view, ViewManager will use the results of this function as the input to the template function.  A simple example would be:
```
Backbone.View.extend({
  serializeData: function() {
    return this.model.toJSON();
  }
});
```
### Rendering hooks
When using the ViewManager render function the view will fire a rendered event once the view has completed rendering to the DOM and it's sub views are restored.

Also ViewManage will call an onRender function if it is implemented.  This allows for a common use case of jquery pluggins that need to be initialized after the template has been rendered.  For example:
```
Backbone.View.extend({
  onRender: function() {
    this.$('#state').select2();
  }
});
```

## <a name="subviews"></a>Subviews

## <a name="livecycle"></a>Life Cycle
