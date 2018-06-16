All voyager admin views are easily overidable.

## Contents
* [Overriding a BREAD View](###View-Overriding)
* [Available Sections](###Layout-Sections)
* [Data Available in the View](###Available-Data)
* [Voyager-specific HTML Attributes](###Special-Attributes)
* [JavaScript Snippets](###Javascript-Snippets)

### View Overriding
* Within your `resources/views` folder, add the following folder structure: `resources/views/vendor/voyager/slug-name` 
where `slug-name` is the slug that you assigned to one of your database tables (aka the _name_ of the table).
* Within this folder, you can create two files
    * `browse.blade.php` - the landing page for one of your data types when navigating with the admin menu. (The __B__ view in BREAD)
    * `edit-add.blade.php` - the edit/add screen for each instance/record in a given table.

To avoid having to create your own overriding controller (something that will be covered at a later date), you're going to want to extend voyager's master layout. This layout will include configurable and overridable sections while also conserving voyager's current layout.
    * `@extends('voyager::master')` should be at the very top of your view

_Also_ worth noting is that bootstrap 3 classes are available to use

### Layout Sections
There are __5 sections__ available for you to override
* `page_title` - accepts one argument to use for `title` innerHtml
* `css` - special styles for this form specifically
* `page_header` - where, typically, the page's header goes (E.g. Edit Post)
* `content` - where your form will go
* `javascript` - for special form field javascript logic such as slugify and date time pickers. jQuery is available within this section.

### Available Data
Within these views, there are variables available for you to use that pertain to the current form.
* `$dataTypeContent` - if you are currently editing an _existing record_, this will be an instance of the current model. It will contain all field values for the current record. Used for pre-populating the values of the edit form fields. 
* `$dataType` - holds __all__ the information regarding the current model. Meaning bread configuration for each table column, display names, etc. This is helpful in determining which form field template to render.
    * The object has the following fields
        * `browseRows` [_Array of DataRow objects_] - all _fields/table columns_ that you gave __browse__ permissions.
        * `editRows`[_Array of DataRow objects_ ] - all fields that are editable (fields with the edit field checked)
        * Even though I will eventually write more in depth documentation on the `DataRow` object's fields, the most important ones to know off the bat are:
            * `field` - the `name` html attribute / column name
            * `type` - how the field will be rendered / appear on the edit screen (such as a dropdown or text field)
            * `display_name` - the display name set in the BREAD configuration

When it comes to actual creation of the form,the required attributes per input are standard fare. 
* `type` (if the form field you're using typically uses a type attribute)
* `title` - will be the same as the table column name(with exception to relationship fields)
    * title names are not so direct if the form field corresponds to model relationships. They all, however, follow the same formula
        * `currenttablename_relationshiptypename_othertablename_relationship`
        * E.g. In order to display a dropdown of users to set as the current post's author, you would set a relationship where post _belongs to_ a user. The corresponding field title would be: `posts_belongsto_user_relationship`
            * Now comes the difference between plural and singular naming. As of Voyager 1.0, table names _must_ be pluralized. Something that will be fixed in future versions. So given that the current model will always appear first in the title, the first table name in the formula will be plural. Next is the relationship name. This is of course, interchangeable with the other possible relationships. Now I cannot confirm this as of writing this documentation, but the other relating table will be singular or plural _depending on the name you gave the laravel model file_. In my case, I related posts to the `App\User` model - despite the table name being plural. (This is just by normal MVC convention of keeping model names singular). So until I can firmly confirm this is how the naming is resolved, I would experiment further with how relationship field naming is done.

### Special Attributes
* To Be Written
    * How slugify is handled

### Javascript Snippets
* To Be Written




