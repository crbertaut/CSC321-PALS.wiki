### [_app/assets/*_](../tree/master/app/assets)
Assets include images, javascripts (_.js_ and _.coffee_), and stylesheets (_.scss_). Our stylesheets are written in Sass, a popular CSS extension language. [_application.scss_](../blob/master/app/assets/stylesheets/application.scss) contains most of the styles that appear on the user-facing site, while [_active_admin.scss_](../blob/master/app/assets/stylesheets/active_admin.scss) contains the styles found on the admin site.

---

### [_vendor/assets/*_](../tree/master/vendor/assets)
'Vendor' assets are third party resources. The PALS project includes assets from [Masked Input](MaskedInput) (for formatting fields as you type) and [HTML Kickstart](http://www.99lime.com/elements/) (for certain style elements, like buttons).

(We suspect that vendor assets should remain unchanged, but we haven't always abided by this rule; specifically, we've modified `fieldset` in _stylesheets/kickstart-forms.scss_, and probably some stuff in _stylesheets/kickstart-buttons.scss_. In the future, however, when you want to change elements in the vendor stylesheets, you should probably just override them with something in _application.scss_ or _active_admin.scss_ in the project's main assets folder...)