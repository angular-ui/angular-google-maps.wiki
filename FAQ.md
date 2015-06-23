# Frequently Asked Questions

*Please also check [the website's FAQ list](http://angular-ui.github.io/angular-google-maps/#!/faq).*

If you feel like anything's missing or could be clarified, or if you'd like to add a new Q&A to the FAQ list, please contribute!

## Why am I getting an error when evaluating `control.getGMap()`? Why is `control.getGMap` undefined?

All control objects are guaranteed to be augmented with their control methods **only** when the `uiGmapIsReady` service's promise has resolved.

Note that the `uiGmapGoogleMapApi` service/promise does **not** signal that control objects have been augmented with their control methods. Its purpose is to signal that the Google Maps JS API has been loaded (i.e. that the `google.maps` global object is available).

Please see [the API reference](http://angular-ui.github.io/angular-google-maps/#!/api) for details on `uiGmapIsReady`.