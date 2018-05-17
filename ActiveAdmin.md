[(Documentation)](https://activeadmin.info/documentation.html)

### [_app/admin/*_](../tree/master/app/admin)
ActiveAdmin resources and pages are located here. Each resource file corresponds to a model in the main Rails app, and it is basically a set of views and a controller in one. To register a new model, run the command:

```
   rails g active_admin:resource SingularName
```

You can also register a page that is not connected to a model by manually creating a _.rb_ file and pasting the following code:

```ruby
   ActiveAdmin.register_page "Example" do
      content do
         # Stuff
      end
   end
```

The menu bar for ActiveAdmin is ordered according to the `menu priority` specified at the tops of these _.rb_ files. Including `menu false` will remove the resource or page from the menu bar.

### —Resource Components—

• `permit_params` defines which of the resource's attributes can be modified by the admin.

• `index` defines the layout of the index table for a resource.

• `filter` specifies a filter to include in the sidebar of the index page.

• `form` defines the layout and input fields for a resource's edit page.

• `show` defines the layout of the details page for a specific instance of the resource.

• `controller` defines controller actions on the resource like create, edit, and update.

* `member_action` defines a controller action, but for a single resource (versus the collection)

---

### [_app/assets/stylesheets/active_admin.scss_](../tree/master/app/assets/stylesheets/active_admin.scss)
The project-specific CSS associated with ActiveAdmin pages is found here. This file is basically what makes ActiveAdmin look like the user-facing site. It does this by overriding a bunch of official ActiveAdmin CSS styles. (We couldn't find a better way to change the layout and visuals. ActiveAdmin really is not friendly when it comes to customizing the look.)

---

### [_app/views/admin_users/*_](../tree/master/app/views/admin_users)
ActiveAdmin is linked to Devise. The relevant views are located here.

---

### [_config/initializers/active_admin.rb_](../tree/master/config/initializers/active_admin.rb)
This is the ActiveAdmin initializer. In the initializer, you can configure the site title, namespace, root path, batch actions, footer, and more. Initializers are run at boot, so if you change an initializer, you must restart the server
to see your changes.

---

(We also have <b>ActiveAdmin Addons</b> installed, whose initializer can be found in _config/initializers/activeadmin_addons.rb_. Addons is mainly there for the numeric range filter option, but it has many more features that future groups may find useful. The documentation is [here](https://github.com/platanus/activeadmin_addons/blob/master/README.md).)