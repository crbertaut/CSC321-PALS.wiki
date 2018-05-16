# Assets

### <i>app/assets/*</i>
Assets include images, javascripts (<i>.js</i> and <i>.coffee</i>), and 
stylesheets (<i>.scss</i>). Our stylesheets are written in Sass, a popular CSS
extension language. <i>application.scss</i> contains most of the styles that
appear on the user-facing site, while <i>active_admin.scss</i> contains the
styles found on the admin site.

---

### <i>app/vendor/assets/*</i>
'Vendor' assets are third party resources. The PALS project includes assets from
<a href="#maskedinput">Masked Input</a> (for formatting fields as you type) and 
<a href="http://www.99lime.com/elements/">HTML KickStart</a> (for certain style
elements, like buttons).

(We suspect that vendor assets should remain unchanged, but we haven't always
abided by this rule; specifically, we've modified 
<code style="color:red">fieldset</code> in 
<i>stylesheets/kickstart-forms.scss</i>, and probably some stuff in 
<i>stylesheets/kickstart-buttons.scss</i>. In the future, however, when you want 
to change elements in the vendor stylesheets, you should probably just override 
them with something in <i>application.scss</i> or <i>active_admin.scss</i> in
the project's main assets folder...)