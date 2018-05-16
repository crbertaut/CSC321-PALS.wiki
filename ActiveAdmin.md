[(documentation)](https://activeadmin.info/documentation.html)

### <i>app/admin/*</i>
ActiveAdmin resources and pages are located here. Each resource file corresponds 
to a model in the main Rails app, and it is basically a set of views and a 
controller in one. To register a new model, run the command:

<code>&emsp;rails g active_admin:resource SingularName</code>

You can also register a page that is not connected to a model by manually 
creating a <i>.rb</i> file and pasting the following code:

<code>&emsp;ActiveAdmin.register_page "Example" do<br>
&emsp;&emsp;&emsp;content do<br>
&emsp;&emsp;&emsp;&emsp;&emsp;# Stuff<br>
&emsp;&emsp;&emsp;end<br>
&emsp;end</code>

The menu bar for ActiveAdmin is ordered according to the 
<code>menu priority</code> specified at the tops of these 
<i>.rb</i> files. Including <code>menu false</code> will 
remove the resource or page from the menu bar.

### —Resource Components—

• <code>permit_params</code> defines which 
of the resource's attributes can be modified by the admin.

• <code>index</code> defines the layout of
the index table for a resource.

• <code>filter</code> specifies a filter 
to include in the sidebar of the index page.

• <code>form</code> defines the layout and
input fields for a resource's edit page.

• <code>show</code> defines the layout of
the details page for a specific instance of the resource.

• <code>controller</code> defines
controller actions on the resource like create, edit, and update.

---

### <i>app/assets/stylesheets/active_admin.scss</i>
The project-specific CSS associated with ActiveAdmin pages is found here. This 
file is basically what makes ActiveAdmin look like the user-facing site. It does
this by overriding a bunch of official ActiveAdmin CSS styles. (We couldn't find 
a better way to change the layout and visuals. ActiveAdmin really is not
friendly when it comes to customizing the look.)

---

### <i>app/views/admin_users/*</i>
ActiveAdmin is linked to Devise. The relevant views are located here.

---

### <i>config/initializers/active_admin.rb</i>
This is the ActiveAdmin initializer. In the initializer, you can configure the
site title, namespace, root path, batch actions, footer, and more. Initializers
are run at boot, so if you change an initializer, you must restart the server
to see your changes.

---

(We also have <b>ActiveAdmin Addons</b> installed, whose initializer can be found in
<i>config/initializers/activeadmin_addons.rb</i>. Addons is mainly there for the
numeric range filter option, but it has many more features that future groups
may find useful. The documentation is [here](https://github.com/platanus/activeadmin_addons/blob/master/README.md).