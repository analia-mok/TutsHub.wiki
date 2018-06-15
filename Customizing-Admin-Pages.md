Voyager does allow for each overriding of its BREAD views. 

1. Within your `resources/views` folder, add the following folder structure: `resources/views/vendor/voyager/slug-name` 
where `slug-name` is the slug that you assigned to one of your database tables (aka the _name_ of the table).
1. Within this folder, you can create two files
    * `browse.blade.php` - the landing page for one of your data types when navigating with the admin menu. (The __B__ view in BREAD)
    * `edit-add.blade.php` - the edit screen for each instance/record in a given table.
1. To avoid having to create your own overriding controller (something that will be covered at a later date), you're going to want to extend voyager's master layout. This layout will include configurable and overridable sections while also conserving voyager's current layout.
    * `@extends('voyager::master')` should be at the very top of your view
1. There are __5__ sections available for you to override
    * `page_title` - accepts one argument to use for `title` innerHtml
    * `css` - special styles for this form specifically
    * `page_header` - where, typically, the page's header goes (E.g. Edit Post)
    * `content` - where your form will go
    * `javascript` - for special form field javascript logic such as slugify and date time pickers. jQuery is available within this section.