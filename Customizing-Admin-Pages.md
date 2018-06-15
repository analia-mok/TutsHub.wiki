Voyager does allow for each overriding of its BREAD views. 

1. Within your `resources/views` folder, add the following folder structure: `resources/views/vendor/voyager/slug-name` 
where `slug-name` is the slug that you assigned to one of your database tables (aka the _name_ of the table).
1. Within this folder, you can create two files
    * `browse.blade.php` - the landing page for one of your data types when navigating with the admin menu. (The __B__ view in BREAD)
    * `edit-add.blade.php` - the edit/add screen for each instance/record in a given table.
1. To avoid having to create your own overriding controller (something that will be covered at a later date), you're going to want to extend voyager's master layout. This layout will include configurable and overridable sections while also conserving voyager's current layout.
    * `@extends('voyager::master')` should be at the very top of your view
    * _Also_ worth noting is that bootstrap 3 classes are available to use
1. There are __5 sections__ available for you to override
    * `page_title` - accepts one argument to use for `title` innerHtml
    * `css` - special styles for this form specifically
    * `page_header` - where, typically, the page's header goes (E.g. Edit Post)
    * `content` - where your form will go
    * `javascript` - for special form field javascript logic such as slugify and date time pickers. jQuery is available within this section.
1. Within these views, there are variables available for you to use that pertain to the current form.
    * `$dataTypeContent` - if you are currently editing an _existing record_, this will be an instance of the current model. It will contain all field values for the current record. Used for pre-populating the values of the edit form fields. 
    * `$dataType` - holds __all__ the information regarding the current model. Meaning bread configuration for each table column, display names, etc. This is helpful in determining which form field template to render.
        * The object has the following fields
            * `browseRows` [_Array of DataRow objects_] - all _fields/table columns_ that you gave __browse__ permissions.
            * `editRows`[_Array of DataRow objects_ ] - all fields that are editable (fields with the edit field checked)
            * Even though I will eventually write more in depth documentation on the `DataRow` object's fields, the most important ones to know off the bat are:
                * `field` - the `name` attribute / column name
                * `type` - how the field will be rendered / appear on the edit screen (such as a dropdown or text field)
                * `display_name` - the display name set in the BREAD configuration
