# Presentation

Add the possibility for an administrator of a MONARC instance to set custom templates for deliveries.

> This feature is also covered in the frame of [this more major feature](https://github.com/monarc-project/MonarcAppFO/wiki/feature-organizations#organization).

Administrators of a MONARC instance would be able to upload templates for deliveries.

One template per languages per step (category of deliverable) of the MONARC method. The default behavior must be to use the [templates bundled with MONARC](https://github.com/monarc-project/MonarcAppFO/tree/master/deliveries/cases).

* the administrator of a front office won't be able to delete templates provided by a back office (or the default templates bundled with MONARC);
* the administrator of a front office will be able to upload custom templates directly on the front office.
* to go further it should also be considered to allow several templates per languages per category of deliverable. This do not add to much complexity on the back end (models) of MONARC. But the user interface to manage the templates in the front office should stay usable and friendly;
