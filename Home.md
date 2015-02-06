Use the Site Settings plugin to create admin fields for storing short text snippets for use in your theme templates. For example, an email or phone number that is displayed via your header.php template.

It can also be used for storing data which you may need to reference such as the ID of a page or a post category which you use to feature posts on your home page.

Storing these settings in the admin is preferable to hardcoding them into your templates so they can be updated easily.

### Documentation

* How to add settings to the admin page. _(coming soon)_
* Types of settings field. _(coming soon)_
* How to use site settings in template files. _(coming soon)_

### Actions

* `site_settings_register`  
_Hook on to this action to register admin sections and fields using the API functions._

### API

* `Site_Settings::get( $option )`  
_Get a setting._
* `Site_Settings::get_options()`  
_Get all settings._
* `Site_Settings_Admin_Screen::add_section( $section, $title )`  
_Add an admin section._
* `Site_Settings_Admin_Screen::add_field( $name, $title, $args )`  
_Add an admin field._