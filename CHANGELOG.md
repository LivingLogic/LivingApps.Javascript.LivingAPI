# Changes

## 1.44.0 (2026-12-22)

Update to UL4 1.20.0. `dist/esm-static/livingapi.js` and
`dist/esm-npm/livingapi.js` now import this version too (before they still
imported UL4 1.16.1).


## 1.43.0 (2026-12-09)

`Record.delete()` is idempotent now: a second call doesn't call the handler
again (and returns `undefined`).

`FileAttachment` has the new attribute `public`: Is the file publicly
accessible, i.e. can it be downloaded by everyone (even without being logged
in)? `add_file_attachment()` has a new argument for it, which defaults to
`false`. In UL4 it is named `public`, in Javascript `public_` (since `public`
is a reserved word). In the UL4ON dump `public` is the last attribute (after
`value`).

The methods `add_note_attachment()`, `add_url_attachment()`,
`add_json_attachment()` and `add_file_attachment()` of apps, app groups,
records and users can be called from UL4 templates now.

`add_file_attachment()` failed with a `ReferenceError`. This has been fixed.
The `add_*_attachment()` methods now really add the new attachment to the
map `attachments` (before they set a property on the `Map` object, so the
attachment couldn't be found via `attachments.get()` or by iterating).


## 1.42.0 (2026-12-01)

`Control` has the new attributes `params` and `userparams` for the parameters
of the control (those for all users and those of the current user). Both are
part of the UL4ON dump (after the translations, i.e. before the attributes
of the subclasses), but they are always `null` for now.


## 1.41.0 (2026-11-26)

App parameters can now have a version that is specific to the current user
(database version 144): `App` has the new attribute `userparams` (a map of
the parameters of the app that are specific to the current user), and
`app.p_...` and `app.pv_...` prefer these over the parameters in
`app.params`. `AppParameter` has the new attributes `user` (the user for
which the parameter is specific, `null` for a parameter that applies to all
users) and `user_override` (may users have their own version of this
parameter?).

Users can now have attachments: `User` has the new attribute `attachments`
(`null` for every user except the current one, and when the attachments
haven't been loaded on the server), and `Attachment` has the new attribute
`user`.


## 1.40.0 (2026-11-03)

`Globals` has two new read-only attributes for the versioned template
library: `template_libraries` is a dict that maps each available version
number to a `TemplateLibrary` object, and `template_library_version` is the
version that is used for rendering (the version of the app the dump was made
for).

`App` has a new attribute `template_library_version` that specifies which
version of the template library the app uses. It can be set from UL4 (to an
int); setting it to a version that isn't in `globals.template_libraries`
raises an error.

The new class `TemplateLibrary` describes one version of the template
library. It has the read-only attributes `version`, `label`, `description`,
`templates` and `parameters`.

The UL4ON attributes of `Globals` now contain the `form` string at the
position where the Java gateway dumps it. Previously it was missing, so that
`view_template_id` received the form string, `email_template_id` the view
template id and `view_id` the email template id. The attributes
`externaldatasources` and `template_params` have been added to the UL4ON
attributes too.

This mirrors the changes in the Java and Python LivingAPI.

`User` has a new attribute `colorscheme`: the preferred browser color scheme
of the user as one of the strings `"light"`, `"dark"` or `"auto"` (dumps from
an older database default to `"auto"`).


## 1.39.0 (2026-10-05)

`AppLookupControl` and `MultipleAppLookupControl` have a new read-only
attribute `on_delete` that specifies what happens when a record that is
referenced by a field of this control gets deleted: `null` means that the
reference is set to `null`, `"restrict"` means that deleting the referenced
record is prevented and `"cascade"` means that the referencing record is
deleted too. This mirrors the changes in the Java and Python LivingAPI (where
the attribute can also be changed and saved).


## 1.38.0 (2026-09-18)

`Globals` has a new read-only attribute `sys_lang` that contains the system
language (e.g. `de` or `en`), i.e. the fallback language that is used when
no translation for `globals.lang` exists.


## 1.37.0 (2026-09-17)

`App` has a new method `typename(form)` that returns the type name in the
noun form `form` (e.g. `nom_sin` for nominative singular) for the current
language: the form from `translations[globals.lang]` wins, then the form from
the translation for the system language `app.lang`, then the (German) form
stored in the app itself. If none of them has the form `None` is returned.
The read-only attribute `App.typenames` (added in 1.35.0) has been removed
again.

The eight `typename_*` attributes of `App` use the same lookup as
`typename()`. This mirrors the changes in the Java and Python LivingAPI.


## 1.36.0 (2026-09-16)

`AppLang.typenames` is no longer read-only: It can be set from UL4 (to a dict
or `None`) like the other attributes of the translation objects. A new
translation object (e.g. created via `app.translations.en`) now starts with
an empty dict as `typenames` instead of `None`. This mirrors the changes in
the Java LivingAPI.


## 1.35.0 (2026-08-28)

The eight `typename_*` attributes of `AppLang` have been replaced by the
new read-only attribute `typenames`: a map that maps noun form identifiers
(e.g. `nom_sin` for nominative singular) to the type name in that form.
This supports arbitrary per-language forms instead of the fixed eight German
forms. The `typename_*` attributes of the `App` itself are unchanged
(they hold the system language version); their getters now take the `typenames`
map of the translation for the current language into account.

`App` has a new read-only attribute `typenames` that mirrors the `typenames`
map of the translation for the current language (`globals.lang`), falling
back to the noun forms for the system language.


## 1.34.0 (2026-08-19)

Added support for the translations of the multilingual attributes of apps,
app groups, controls and lookup items via the new classes `AppLang`,
`AppGroupLang`, `ControlLang` and `LookupItemLang`.

The multilingual attributes themselves (e.g. `control.label`) remain plain
strings: their getters now return the translation matching `globals.lang`.
A label from the active view still wins over the translation, and when
there's no translation (or the translated attribute is `None`) the attribute
of the object itself is used.

All translations are accessible (and modifiable) in UL4 via the new
attribute `translations` whose attributes are the language codes (the
language attributes are available in Javascript too, e.g.
`control.translations.de`). Accessing a known language for which no
translations exist yet creates a new empty translation object. Note that (as with all other LivingAPI objects) changes
to translation objects can not be saved back to the database.

Setting e.g. `control.label` still sets the attribute of the control itself
and never touches the translations.


## 1.33.0 (2025-06-24)

Added the `App` attribute `order`.


## 1.32.0 (2025-04-27)

Added the `Attachment` attribute `namespace`.

Attachments can now be attached to `App`s and `AppGroup`s too.

Added `Record`, `App` and `AppGroup` methods `add_note_attachment`,
`add_url_attachment`, `add_json_attachment` and `add_file_attachment`.


## 1.31.0 (2025-04-17)

Fix `AppParameter.full_identifier` when there is no identifier.

Renamed flag fields in `DataAction`.


## 1.30.0 (2025-04-17)

Added the attribute `AppParameter.full_identifier`.

Fixed UL4ON registration for `DataAction`.

Added `DataAction` to the `la` UL4 module.


## 1.29.0 (2026-04-16)

Added the new type `DataAction`.

Added the `App` attributes `filter_default`, `sort_default`, `filter_owndata`,
`permissions` and `data_actions`.

Added the `AppParameter` attribute `namespace`.


## 1.28.0 (2026-03-18)

Added the `Control` attributes `base_mode` and `in_sum`.

Made `StringControl.placeholder` settable.


## 1.27.0 (2026-03-03)

Renamed the grammatical UL4 field names to `typename_grammatical_gender`,
`typename_nominative_singular`, `typename_genitive_singular`, `typename_dative_singular`,
`typename_accusative_singular`, `typename_nominative_plural`, `typename_genitive_plural`,
`typename_dative_plural` and `typename_accusative_plural`.


## 1.26.0 (2026-01-30)

The `placeholder` attribute has been removed from `NumberControl`, `NumberField`,
`DateControl` and `DateField`. Only `StringControl` and `StringField` have a
attribute now.


## 1.25.0 (2026-01-30)

Make the `placeholder` attribute setable for subclasses of `PlaceholderControl`.

Reflect that attribute in the appropriate `Field` subclasses.


## 1.24.0 (2026-01-14)

Added the attribute `Control` attributes `in_structured_search`,
`in_fulltext_search` and `in_expert_search`.


## 1.23.0 (2025-08-20)

Added the attribute `Gbobals.free`.


## 1.22.0 (2025-08-20)

Added the internal attribute `App.internl_id`. Added the attributes `filter` and
`sort` to `DataSource` and `DataSourceChildren`.


## 1.21.0 (2025-08-04)

Add the attributes `App.ai_generated`, `AppGroup.description` and
`AppGroup.image`.


## 1.20.0 (2025-06-24)

`Control.mode` is now settable.

The attribute `App.recordcount` has been renamed to `record_total`.
Attributes `record_start` and `record_count` have been added that
contain paging information (when paging parameters are in use or vSQL
expressions for paging have been configured).

Similar attributes (`record_total`, `record_start` and `record_count`)
have been added to `RecordChildren`.


## 1.19.0 (2025-05-20)

Added `AppGroup.params` (i.e. `AppParameter` objects attached to the `AppGroup`).

Replace `AppParameter.owner` with `AppParameter.app` and `AppParameter.appgroup`.


## 1.18.2 (2025-05-14)

Fixed bug in `RecordChildren[ul4.symbols.type]`.


## 1.18.1 (2025-03-25)

Added missing attribute `Control._required_in_view` and fixed logic of
the `required` getter method.


## 1.18.0 (2025-03-13)

Added attributes `Globals.groups`, `AppGroup.main_app` and `App.main`.

Added type `ViewTemplateInfo` and attribute `App.viewtemplate`.


## 1.17.0 (2025-01-17)

Added class `AppGroup` and attributes `App.group` and `App.main`.


## 1.16.0 (2025-01-13)

Added `Control` attributes `description`, `in_mobile_list` and `in_text`.

Added `Control.in_list` as an alias for `Control.priority`.

`Control.required` now works independent of an active view. However when
a view is active it mirrors the view fields "required" status.

Added `Field` attributes `description`, `in_list`, `in_mobile_list`, `in_text`
that mirror the `Control`s attributes.


## 1.15.0 (2024-11-25)

Add `MenuItem.on_view_template`.


## 1.14.0 (2024-11-25)

Setting a `BoolField` to an empty string now sets the value to `None`. Setting
it to a case insensitive version of `"false"`, `"off"`, `"0"` or `"no"` sets
it to `False`.

Added `App` attributes `gramgen`, `typename_nom_sin`, `typename_gen_sin`, 
`typename_dat_sin`, `typename_acc_sin`, `typename_nom_plu`, `typename_gen_plu`,
`typename_dat_plu` and `typename_acc_plu` which provide a name for the type
of records of an app.

Added classes `DataSourceChildren` and `RecordChildren` which provide an
enhanced way to store record children.

Add `Field.mode` which inherits `Control.mode` but can be changed.

Fixed super constructor call in `AppLookupChoiceField.constructor`.


## 1.13.0 (2024-11-07)

Setting a `BoolField` to an empty string now sets the value to `False`.


## 1.12.0 (2024-10-08)

Add new UL4 attribute ``recordedat`` in class ``File`` which holds the point in time when
the file was recorded.


## 1.11.0 (2024-09-10)

Add new UL4 attributes `search_url`, `search_param_name` and `target_param_name` in
`AppLookupChoiceControl` and `AppLookupChoiceField`.


## 1.10.1 (2024-07-18)

`Field.top` and `Field.left` are now actually settable via UL4 templates not
just via Javascript code.


## 1.10.0 (2024-07-18)

The new attributes `Field.top`, `Field.left`, `Field.width` and `Field.height`
mirror the `Control` attributes of the same name.

`top` and `left` are settable. If you're in a form and those fields are visible
in the form, the field will be moved to the appropriate position.


## 1.9.0 (2024-07-04)

The LivingApps platform now provides an NPM proxy. To use the module version
of the LivingAPI from that proxy use the new build version stored in
`dist/esm-npm` like this:

```js
import * as la from '/npm/@livinglogic/livingapi@1.9.0/dist/esm-npm/livingapi.js';
```

## 1.8.0 (2024-06-18)

Add field `required` in class `Field`.


## 1.7.0 (2024-05-31)

Fix handling of UL4 arguments for `Globals.log_debug()` and related functions.
This means that for calling them from Javascript code a list of parameters
must be passed now.

Update templates now get called when a selection is made in a `lookup/choice`,
`applookup/choice`, `multiplelookup/choice` or `multipleapplookup/choice`
field.


## 1.6.0 (2024-05-21)

Add methods `Record.edit_url()`, `Record.display_embedded_url()`,
`Record.display_standalone_url()` and `Record.display_url()`.


## 1.5.0 (2024-04-04)

Add method `Globals.qrcode_url()`.


## 1.4.1 (2024-02-28)

Properly bump version number.


## 1.4.0 (2024-02-28)

`User` now has an attribute `globals`.

All URLs that the LivingAPI now uses are always absolute (i.e. the
return values of `Globals.scaled_url()`, `App.template_url()`,
`Record.edit_url()`, etc. and the attributes `File.url` and `File.archive_url`).


## 1.3.3 (2023-12-19)

Fix `GeoField._get_dom_value()`.


## 1.3.2 (2023-12-19)

Added `globals` attribute to `File` and `Geo` objects.


## 1.3.1 (2023-12-08)

Register class `MutableAppParameter` for UL4ON loading.


## 1.3.0 (2023-12-08)

Added class `MutableAppParameter`.


## 1.2.3 (2023-10-04)

Pass the variable `datasources` to the update template when it gets rendered.


## 1.2.2 (2023-07-12)

Add methods `home_url()`, `datamanagement_url()`, `import_url()`, `tasks_url()`, 
`datamanagement_config_url()`, `permissions_url()` and `datamanageview_url()`
to class `App` which return the relative URLs for the respective menus.

Add methods `my_apps_url()`, `my_tasks_url()`, `catalog_url()`, `chats_url()`,
`profile_url()`, `account_url()` and `logout_url()` to class `Globals` which
return the relative URLs for the respective menus.


## 1.2.1 (2023-06-29)

Fixed `File.url` and attributes of `File`.


## 1.2.0 (2023-06-29)

Merge app fields `iconlarge` and `iconsmall` into `image`.

Merge user fields `avatarlarge` and `avatarsmall` into `image`.

Merge image layout control fields `original` and `scaled` into `image`.

Remove `ImageAttachment`.

Added attribute `z_index` to `Control`, `ViewControl` and `LayoutControl`.

Added attribute `MenuItem.accessible`.


## 1.1.4 (2023-04-12)

Fixed `Globals.dist` when the distance is zero (which would lead to a division
by zero).


## 1.1.3 (2023-03-17)

Regenerate minified files.


## 1.1.2 (2023-03-17)

Fix the UL4 module `la` (`la.MenuItem` was broken).


## 1.1.0 (2023-03-17)

Add `Panel` attributes `header_type`, `header_background`, `text_color`,
`background_color1` and `background_color2`.


## 1.0.1 (2023-03-16)

Fixed name of the attribute for the "nothing selected" option: `nonekey` has
been renamed to `none_key` and `nonelabel` has been renamed to `none_label`.

Added the class `MenuItem` and `Panel` and the `App` attributes `menus` and
`panel` for the menus/panels that appear on various LivingApps pages.

Added attribute `App.datasource`.

Fixed name of "geo distance" method (`Globals.dist()`).


## 1.0.0 (2023-02-02)

The image of a `ImageLayoutControl` can now be changed (via Javascript and UL4).

Change format of tag to use `1.0.0` instead of `rel-1-0-0`.


## 0.16.0 (2022-11-29)

Added property `View.globals`.

Added methods `Field.add_error(error)` and `Field.set_error(error)`.

Fixed various implementations of the `[ul4.symbols.setattr]` method.

Added `LayoutControl.visible` as a property and a UL4 attribute.


## 0.15.0 (2022-11-02)

Added the following methods to `App`: `template_url`, `new_embedded_url` and
`new_standalone_url`.

Added the following methods to `Record`: `template_url`, `edit_embedded_url` and
`edit_standalone_url`.

Update attributes of `AppParameter`.


## 0.14.3 (2022-07-11)

Pass `app` when rendering the update templates.

Updated dependencies.


## 0.14.2 (2022-06-17)

Fixed a typo in the setter for `Field.value`.


## 0.14.1 (2022-06-17)

When setting a field to a value in the form, avoid creating `Record.values`
when we don't have to.

Treat `null` as an empty value for string fields, instead of generating the
string `"null"`.


## 0.14.0 (2022-06-14)

Merged form functionality into the LivingAPI, i.e. in mode `form/*/*` when
getting or setting field attributes of fields of the global `record` variable,
values are fetched from/set on the DOM.

Added support for UL4 type objects for all LivingAPI classes.

Added support for custom attributes (whose name starts with `x_`) to most
LivingAPI classes.

Added several shortcut attributes for layout controls and parameters.

`Globals` now supports the standard LivingAPI logging functions
(`Globals.log_debug()` etc.) They log to the Javascript console.

Added `ButtonLayoutControl`.

Added `Globals.current_geo()` which returns the current geographical location
(which must be set beforehand via `Globals.set_current_geo()`).

Added attributes to `NumberControl`: `precision`, `minimum` and `maximum`.

Updated `File` attributes: Added `url`, `archived_url`, `archive` and `geo`.


## 0.13.2 (2022-02-22)

Fixed handling of `ul4.Date_` objects in `DateFieldBase.validate()`
(and subclasses).


## 0.13.1 (2021-12-22)

Fixed creating `Field` objects: Now for each control type the matching field
type will be used: e.g. the value for a `StringControl` will be in a
`StringField`.

Fix setting the initial value of a field: Now the value goes through the
normal field validation.


## 0.13.0 (2021-11-30)

Renamed `AppLookupControl.lookupapp` to `lookup_app` and
`AppLookupControl.lookupcontrols` to `lookup_controls`.

Add the following attributes for hierarchical applookup to ``AppLookupControl``:
``local_master_control``, ``local_detail_controls`` and ``remote_master_control``.

Add attribute `favorite` to `App` and expose it to UL4. Expose `superid` to
UL4ON.

Rename `App.language` to `App.lang`.

Added `Globals.mode` which is the template mode we're running in. Valid values
are `"form/new/init"`, `"form/new/search"`, `"form/new/failed"`,
`"form/new/presave"`, `"form/new/postsave"`, `"form/edit/init"`,
`"form/edit/search"`, `"form/edit/failed"`, `"form/edit/presave`,
`"form/edit/postsave"`, `"view/list"`, `"view/detail"`, `"view/support"`,
`"email/text` and `email/html"`.

Most LivingAPI objects are now persistent objects.

Updated the code to directly use `Set` and `Map`.

Implement `Globals.scaledURL()`.

All LivingAPI object now implement `toString()` (by calling `repr()`).

Add the classes `ViewControl`, `HTMLLayoutControl` and `ImageLayoutControl` and
attributes `View.controls` and `App.active_view`.

Setting `App.active_view` to a `View` objects makes `Control` attributes honor
the additional information defined in the `View`.

Added `View` attributes `lang`, `controls` and `layout_controls`.

Added `App` attribute `layout_controls`.

Added various `Control` attributes that are used in `View`s: `top`, `left`,
`width`, `height`, `default`, `tabindex`, `minlength`, `maxlength`, `required`,
`placeholder`, `mode`, `labelpos`, `autoalign` and `labelwidth`.

Added attribute `format` to `DateControl`.

Added attributes `none_key` and `none_label` to `LookupControl`,
`MultipleLookupControl`, `AppLookupControl` and `MultipleAppLookupControl`.

Implemented field value validation and support for field default values.


## 0.12.0 (2020-08-31)

Added classes `FileSignatureControl` and `HTMLControl`.

Added attributes `Globals.app` and `Globals.record`.


## 0.11.1 (2020-04-06)

Updated dependencies.


## 0.11.0 (2019-07-24)

Add support for the following attributes of the ``globals`` objects: ``lang``,
``datasources`` and ``hostname``.


## 0.10.0 (2019-05-13)

The UMD version is the default now (i.e. in `package.json/main`).

Update to UL4 1.1.0 (which has the same change).


## 0.9.1 (2019-05-13)

Removed test file.


## 0.9.0 (2019-05-13)

Fixed the package name in `package.json`.


## 0.8.0 (2019-05-13)

The LivingAPI source is a Javascript module now. However the default babeled
version in `dist/umd/livingapi.js` still uses UMD to support both Node and the
browser. For the module version use `dist/esm-node/ul4.js` (if you want to
use the module from Node) or `dist/esm-static/ul4.js` if you want to use the
module in a modern browser on https://my.living-apps.de/).

Building is now done with `rollup`.


## 0.7.0 (2019-04-15)

Renamed the class `DataSource` to `DataSourceData`.


## 0.6.0 (2019-04-15)

Registered `FlashMessage` with the UL4ON machinery (this shouldn't be
necessary as flash messages should be consumed by the HTML page itself). Moving
them over to Javascript might make sense for reactive frameworks but currently
this doesn't clear the list of flash messages in the server.
