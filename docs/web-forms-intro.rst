.. spelling:word-list::
    yyyy
    Frans
    wo
    Wolof

ODK Web Forms
====================

ODK Central provides a web-based interface to your forms for data edits, to preview form definitions, and to enable data collection from devices other than Android phones. You can learn about how to collect data using web forms in :ref:`the section on managing Submissions <central-web-submissions>`.

ODK is migrating to ODK Web Forms, the modern default experience for new Forms starting in Central v2026.2.0. Forms created prior to that used `Enketo <https://enketo.org/>`_.

This page describes how to :ref:`opt into using ODK Web Forms <web-forms-opt-in>` for all web-based functions, outlines :ref:`upcoming features <features-not-yet-supported>` and documents :ref:`more complex question types <web-forms-question-types>`.

.. _web-forms-opt-in:

Opting into ODK Web Forms in Central
----------------------------------------

ODK Web Forms is the default web forms experience for forms created in Central v2026.2.0 or later. Forms created on prior versions used `Enketo <https://enketo.org/>`_ by default.

To opt an existing form into ODK Web Forms, go to the :guilabel:`Settings` tab for that form. In the :guilabel:`Web forms experience` section, select the :guilabel:`ODK Web Forms` option, read the description, and confirm that you want to opt in.

You can change a form's setting between Enketo and Web Forms at any time. Any form links that users already have will continue to work and will reflect the setting on the server at the time that the form link is loaded. Existing submissions are not affected by switching between web forms options.

.. Linked to from Central
.. _features-not-yet-supported:

Upcoming features
------------------

We've extensively tested ODK Web Forms and consider it ready for production use for most projects. All form logic, major question types, media, translations, repeats, and Entities are supported.

For users who have been using web forms in Central prior to v2026.2.0, here is functionality in Enketo that's coming to Web Forms, in rough order of priority:

* big-image for labels
* no-calendar appearance
* Select from svg
* Launch form offline and save drafts
* Progress bar
* Audio recording in foreground and background
* Grid layout

Please let us know `on the forum <https://forum.getodk.org/c/support/6>`_ what is most important to you.

.. _web-forms-question-types:

Question types
--------------

Most Web Forms functionality is very similar to Collect's. This section describes question types with more complex functionality or that differ from Collect.

Geospatial question types
~~~~~~~~~~~~~~~~~~~~~~~~~~

Web Forms supports :ref:`all of the geo questions supported by Collect <location-widgets>` with some user experience differences to account for the web context. Note that Web Forms users could be filling out forms from computers which generally do not provide as high accuracy locations as mobile devices. Unlike in Collect, using :ref:`start-geopoint <metadata-start-geopoint>` does not currently result in faster location capture.

When designing the geospatial question types for Web Forms, we considered not only the data collection experience but also the data editing experience. In particular, when editing ``geopoint`` questions, Web Forms always shows the :ref:`placement map <web-forms-placement-map>` experience, even if another appearance was used to capture the point.

.. note::

  The recommended minimum screen height for maps is 360 points. On shorter screens, use portrait orientation.

  Maps do not wrap around at the edges of the world.

Geopoint without appearance
"""""""""""""""""""""""""""""

The default geopoint question allows the user to get the location without a map interface. When a user taps the **Get location** button, a dialog will appear, showing the accuracy of the currently-available location or no value if location permissions are not granted yet. If location permissions are not granted yet, the user will also be asked to grant location permissions by their browser.

.. image:: /img/web-forms/geopoint-permission.*
  :alt: Web Forms location permissions request

.. warning::

  Different browsers manage location permissions differently. Some may not prompt for the permission and may require users to go to their settings to grant location access. In Safari on iOS, a denied location permission stays in effect for the open page even after it is changed in Settings. The user must reload the page for the new permission to take effect.

  If a user denies location permissions to a form, that permission will apply for all forms on that server and a user may need to go to browser settings to grant the permission.

Once location permissions are granted to Web Forms, it will start reading location data from available sensors on the device. The current location accuracy will be displayed along with qualitative information about that accuracy to help guide the person filling out the form to get the highest accuracy point possible. Location will continue to update until the user taps the **Save location** button or the accuracy reaches the target accuracy defined by the form, whichever comes first. The target accuracy is the value in the "Location will be saved at N m" message.

.. image:: /img/web-forms/geopoint-refining-accuracy.*
  :alt: Web forms location-finding dialog

Geopoint with `maps` appearance
"""""""""""""""""""""""""""""""

The `maps` appearance allows users to capture their current location while viewing it on a map. After tapping **Get location** and granting permissions, the map automatically zooms to the user’s current location and saves the location. The marker turns green to indicate success and the bottom panel displays Point saved. The user can remove the saved point and try again if needed.

.. image:: /img/web-forms/geopoint-maps-appearance.*
  :alt: Web forms geopoint with maps appearance

.. _web-forms-placement-map:

Geopoint with `placement-map` appearance
"""""""""""""""""""""""""""""""""""""""""

The `placement-map` appearance is similar to `maps`, but also allows the user to manually move the marker. If location permissions are granted, the map zooms to the user’s current location. The marker is saved by tapping on the map. The marker can be dragged to adjust the position. The user can remove the marker and try again at any time before moving on.

For both `maps` and `placement-map` appearances, location capture stops when the user scrolls away from the question.

.. image:: /img/web-forms/geopoint-placement-map-appearance.*
  :alt: Web forms geopoint with placement-map appearance

Geoshape
""""""""

A series of points that form a closed polygon. Points can be added by tapping the screen to place each point. Each coordinate is represented by small circles with outlines. These are connected by lines. The last point that was entered has a darker outline. Use the trash bin icon to delete the entire shape or the undo button to go back a step.

.. image:: /img/web-forms/geoshape.*
  :alt: Web forms geoshape

Geotrace
"""""""""

A series of points. Identical to geoshape except that the first and last point may be different and at least 2 points are required.

Points can be added by tapping the screen to place each point. Each coordinate is represented by small circles with outlines. These are connected by lines. The last point that was entered has a darker outline.

.. image:: /img/web-forms/geotrace.*
  :alt: Web forms geotrace

For scenarios requiring precise coordinate adjustments, an advanced panel can be used for manual data entry. Expanding this panel allows users to specify the latitude, longitude, altitude, and accuracy for points. If the user already has the geodata from an external source, they can paste or import the file to replace the existing trace or shape.

.. image:: /img/web-forms/map-advanced-panel.*
  :alt: Web forms advanced panel for geoshape and geotrace

.. _web-forms-google-maps:

Google Maps layers and search
"""""""""""""""""""""""""""""

.. versionadded:: v2026.4.0

By default, map questions use OpenStreetMap. If you have :ref:`enabled Google Maps <central-install-digital-ocean-google-maps>`, map questions use Google Maps instead. A layer button lets you switch between the **Default**, **Satellite**, and **Terrain** views. On phones in landscape orientation, the layer button is hidden due to limited space. A search box at the top of the map lets you type a place or address and move the map there. The map opens with the **Default** layer each time.

To display Google Maps, your browser sends your IP address and the map areas you view to Google. Tap the info button next to the Google attribution section on the bottom of the map for details.

.. image:: /img/web-forms/map-google-layers.*
  :alt: Web Forms map question with Google Maps layers and search

File uploads
~~~~~~~~~~~~

.. image:: /img/web-forms/file-upload.*
  :alt: Web forms geotrace


Web Forms supports uploading image, video, audio, and file attachments such as PDFs using the respective question types. For the :ref:`image question type <default-image-widget>`, users on a mobile device can also take a picture directly with their camera. Devices like laptops that use a desktop browser will not show the capture button, even if they have a built-in camera.

The value of an upload question can also be set by the form itself. Use a static ``default``, a ``trigger``, or ``once()`` so that the value is set exactly once. A plain ``calculation`` is not recommended because it can re-evaluate at any time and replace the file the user chose. If the value is a file attached to the form, only the file name is saved. The file itself is not uploaded. Central will mark the submission as missing an attachment, and the file cannot be downloaded from it. The file still shows when the submission is edited. This is the same in Collect and Web Forms.

Date
~~~~~

.. image:: /img/web-forms/calendar-yyyy-mm-dd.*
  :class: central-partial-screen

The :ref:`date question type <default-date-widget>` without appearance allows the user to enter a date. The user can manually type a date in the text field or click in the field to select a date from a calendar. The date format is based on the form's language, or the browser's language if the form does not have a language set. To change the year, they can press on the current year at the top of the calendar. To change the month, they can use the navigation arrows or press on the current month at the top of the calendar. There are also buttons to clear the date or jump to today.

.. _web-forms-range:

Range
~~~~~

.. versionadded:: v2026.4.0

The :ref:`range question type <range-widgets>` shows tick marks and tick labels on the number line. It also supports the ``no-ticks`` and ``picker`` appearances and the ``tick_interval`` and ``placeholder`` parameters.

.. image:: /img/web-forms/range-ticks-labels.*
  :alt: Range question in Web Forms with tick marks and tick labels

.. _web-forms-selects-images:

Selects with images
~~~~~~~~~~~~~~~~~~~

.. seealso:: :ref:`Best practices for images <label-images-best-practices>`

When you specify :ref:`images for select options <image-options>`, Web Forms displays the options in containers to support visual processing and make selection easier.

.. image:: /img/web-forms/select-with-images.*
  :alt: Select with images in Web Forms

By default, choices with images are displayed in a grid. Each choice container is given the same width and height and the number of columns is determined by the screen width (this is the same as the :ref:`columns appearance <select-columns-widget>`). Images are never distorted or scaled up but they may be scaled down. The maximum image height used is 300 pixels. We recommend using a consistent size for all images and trying your form on the devices you plan to use for data collection.

If you would like to display one choice with image per row, as is the default for Collect, you can use the :ref:`columns-1 appearance <select-columns-n-widget>`.

.. _web-forms-select-from-map:

Select one from map
~~~~~~~~~~~~~~~~~~~

.. versionadded:: v2025.3.0

The :ref:`select one from map question type <select-from-map>` allows users to select an option from choices displayed on a map. Each choice must include a ``geometry`` column in the ``choices`` sheet. The map supports zooming, panning, and tapping features to view details and make a selection. It uses the same :ref:`map layers <web-forms-google-maps>` as the other map questions.

.. image:: /img/web-forms/select-one-from-map.*
  :alt: Select one from map in Web Forms

When defining properties, keep the list concise and easy to read, as it appears in a compact popup on selection.

The following features are not supported yet:

- The ``quick`` appearance
- Offline tiles
- Custom styling for points (``marker-color`` and ``marker-symbol``), lines (``stroke`` and ``stroke-width``) and shapes (``stroke``, ``stroke-width``, and ``fill``)

Annotate, draw, and signature
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Web Forms supports the :ref:`image widget with annotation <annotate-widget>`, the :ref:`draw widget <draw-widget>`, and the :ref:`signature widget <signature-widget>`. All three open a drawing pad where the user can sketch with their mouse, finger, or stylus, and save the result as an image. The annotate and draw widgets provide pen color, zoom, undo, and clear controls; the signature widget uses a fixed black pen and provides only a clear control.

The annotate widget starts from an existing image. The user captures an image with their camera (on devices that support it), uploads one from their device, or uses a default image attached to the form, then draws on top of it.

When the form provides the image, Web Forms shows it and saves it as the answer right away, even before the user draws. If the base image changes later, any drawing is discarded. Collect behaves differently: it only saves an answer after the user opens the annotation screen, and it disables **Take Picture** and **Choose Image** so the provided default image is the one that gets annotated. Web Forms lets the user replace the default image at any time.

As with the upload questions, provide the image with a ``default``, a ``trigger``, or ``once()``. A plain ``calculation`` is not recommended because it can re-evaluate at any time and discard the user's drawing.

.. image:: /img/web-forms/annotate.*
  :alt: Web Forms image widget with annotation

The draw widget opens with a blank drawing pad.

.. image:: /img/web-forms/draw.*
  :alt: Web Forms draw widget

The signature widget opens with a blank pad sized for a handwritten signature.

.. image:: /img/web-forms/signature.*
  :alt: Web Forms signature widget

Form styling
~~~~~~~~~~~~~

.. seealso:: :ref:`Markdown in forms <markdown-in-forms>`

You can style text such as notes, labels, hints, options, and validation messages using Markdown format.

.. image:: /img/web-forms/form-styling.*
  :alt: Styling in Web Forms

.. _web-forms-pages:

Pages
------

.. versionadded:: v2025.3.0

To use pages in a form, set the ``style`` to ``pages`` in the ``settings`` sheet, as described in `the XLSForm documentation <https://xlsform.org/en/#multiple-webpage-forms>`_.

By default, each question is shown on its own page. To show several questions together on one page, put them in a group with the :ref:`field-list appearance <field-list>`.

Unlike Collect, a ``field-list`` group can also contain a repeat and it is shown on the same page, along with the other questions. You can also apply ``field-list`` to a repeat itself. In that case, each repeat instance becomes a page.

Use the :guilabel:`Back` and :guilabel:`Next` buttons to move between pages. Pages where no question is :ref:`relevant <relevants>` are skipped.

Autosave
------------

.. versionadded:: v2026.4.0

Forms can now be configured to automatically store form contents in the user's browser, including any files, photos, and other media that have been captured. This can be useful to protect against losing information when the browser tab is closed unintentionally. This feature is enabled by default for all forms created on v2026.4.0 or later, except for forms with submission encryption enabled. Forms created on earlier versions of Central will have to be manually configured to opt-in to using Autosave.

.. warning::

  Data stored in the browser is not encrypted so it is possible a third party with access to the user's device can access it. If your form may contain sensitive information consider the risks of having this feature enabled and consider disabling it.

When returning to a form the user will be prompted to recover or discard the saved instance. Web Forms will ignore data older than 30 days. The browser may delete stored data at any time, so don't rely on this feature for long-term storage.

Users can only store one record per form per browser, and any further updates will overwrite the stored record with the new version.

Autosave does not run when editing, previewing, or filling in draft forms. When recovering a record any field values passed as URL parameters will be ignored so as not to overwrite the restored state.

To enable or disable Autosave, go to the :guilabel:`Settings` tab for that form. In the :guilabel:`Web forms experience` section, and toggle the :guilabel:`Autosave` checkbox.

Translations
------------

.. seealso::

  :doc:`guide-form-language`

A form can be defined in :doc:`multiple languages <form-language>`. When a form is opened, Web Forms selects the form language in this order:

#. The language the user last selected in Web Forms on that device, if the form includes it or a regional variant of it.
#. The form's default language, if the form designer specified one.
#. The first of the browser's preferred languages that matches a form language.
#. The first language defined in the form.

If the form defines multiple languages, the user may select their preferred language from the language selector dropdown shown at the top of the form.

.. image:: /img/web-forms/language-selector.*
  :alt: The language selector

.. note::

  The selected language is remembered per device and browser and applies to all forms opened from the same server. It can therefore override another form's default language, if that form also includes the remembered language.

Beyond the form's question text, two other kinds of text follow their own language rules:

- **Interface text** (buttons and status dialogs) is available in English, español, français, and bahasa Indonesia. Web Forms uses the one that matches the form language being displayed, falling back to English. If you would like to contribute additional languages, follow the `ODK Central translation guide <https://docs.google.com/document/d/1C0MS_ytAEBHwbMkdR-QrtDrWAAh_EkJo2QRr4XyIOpk>`_ and if you have questions, post in the `translation category <https://forum.getodk.org/c/development/translation/14>`_ on the ODK Forum.
- **Date formats** in calendar widgets follow the form language being displayed, preferring the browser's regional variant of it when there is one. For example, a browser set to Australian English sees Australian date formats in an English form. If date formats are not available for the form language, English formats are used.

For language matching to work, include the language code in parentheses in your language names (for example ``English (en)``), as described in :doc:`form-language`. A language without a code (for example ``Frans``) can still be selected manually, but it cannot be matched to the browser language or remembered across forms; interface text and date formats then follow the browser language. Regional codes such as ``English (en-US)`` are matched exactly when possible; otherwise, any variant of the same base language matches.

.. dropdown:: Detailed language selection scenarios

  The table below shows the expected outcome for combinations of browser language, previously saved selection, and form languages. A dash means not set or not applicable. :guilabel:`Saved` is the language previously selected on the device, :guilabel:`Form language` is the language used for question text, :guilabel:`Interface text` is the language of buttons and dialogs, and :guilabel:`Date formats` is the language that calendar widgets use for date formatting.

  .. raw:: html

    <style>
      table.locale-scenarios-table td:last-child {
        min-width: 28em;
      }
    </style>

  .. csv-table::
    :class: locale-scenarios-table
    :header: "#", "Browser language(s)", "Saved", "Form languages", "Form default", "Form language", "Interface text", "Date formats", "Notes"

    "A", "fr", "—", "fr, en, ar", "en", "en", "en", "en", "Form default wins over browser match"
    "B", "fr", "—", "fr, en, ar", "—", "fr", "fr", "fr", ""
    "C", "wo", "—", "fr, en, ar", "en", "en", "en", "en", "Form default wins over first form language"
    "D", "wo", "—", "fr, en, ar", "—", "fr", "fr", "fr", "Browser language matches no form language; first form language is used"
    "E", "wo", "—", "fr, en, ar", "fr", "fr", "fr", "fr", ""
    "F", "wo", "—", "fr, ar", "fr", "fr", "fr", "fr", ""
    "G", "wo", "—", "fr, ar", "—", "fr", "fr", "fr", "Browser language matches no form language; first form language is used"
    "H", "fr", "—", "ar, en", "en", "en", "en", "en", "Form default wins over first form language"
    "I", "fr", "—", "ar, en", "—", "ar", "en", "ar", "No browser match; first form language is used. Interface text is not available in Arabic, so it falls back to English"
    "J", "fr", "—", "ar, en", "ar", "ar", "en", "ar", "Interface text is not available in Arabic"
    "K", "en", "—", "ar, en", "ar", "ar", "en", "ar", "Form default wins over browser match. Interface text is not available in Arabic"
    "L", "en", "—", "en, ar", "—", "en", "en", "en", ""
    "M", "ar", "—", "en, ar", "—", "ar", "en", "ar", "Interface text is not available in Arabic"
    "N", "wo", "—", "wo, en", "wo", "wo", "en", "en", "Wolof is not available for interface text or date formats; both fall back to English"
    "O", "wo", "—", "wo, en", "—", "wo", "en", "en", "Wolof is not available for interface text or date formats; both fall back to English"
    "P", "wo", "—", "wo, en", "en", "en", "en", "en", "Form default wins over browser match"
    "Q", "en", "—", "wo, en", "en", "en", "en", "en", ""
    "R", "en", "—", "wo, en", "—", "en", "en", "en", ""
    "S", "fr", "—", "en, Frans", "en", "en", "en", "en", ""
    "T", "fr", "—", "Frans, en", "—", "Frans", "fr", "fr", "``Frans`` has no language code, so interface text and date formats follow the browser language"
    "U", "de", "—", "en, Frans", "Frans", "Frans", "en", "de", "``Frans`` has no language code; date formats follow the browser language (German is available for dates but not for interface text)"
    "V", "de", "—", "en, Frans", "—", "en", "en", "en", "Browser language matches no form language; first form language is used"
    "W", "de", "—", "—", "—", "—", "en", "de", "Form has no languages; date formats follow the browser language, interface text falls back to English"
    "X", "de, fr", "—", "fr, en", "—", "fr", "fr", "fr", "German matches no form language; French (the second browser language) matches"
    "Y", "en-NZ, en-AU, es, en", "—", "en, es", "—", "en", "en", "en-AU", "en-NZ matches the form's English; date formats use the closest available browser variant (en-AU, since en-NZ is not available)"
    "Z", "en", "ar", "en, ar", "en", "ar", "en", "ar", "Saved selection wins over both browser match and form default. Interface text is not available in Arabic"
    "AA", "en", "—", "en-AU, en-NZ, en-US", "—", "en-AU", "en", "en", "No exact match; the first English variant defined in the form is used"
    "AB", "en-NZ", "—", "en-AU, en-US", "—", "en-AU", "en", "en-AU", "No exact match; first English variant is used. Date formats use en-AU, since en-NZ is not available"
    "AC", "en-US", "—", "en-AU, en-NZ, en-US", "—", "en-US", "en", "en", "Exact match wins over form order. Date formats fall back to generic English, since en-US is not available"
    "AD", "en-GB", "—", "en-AU, en-US", "en-US", "en-US", "en", "en-GB", "Form default wins over browser match. Date formats use the browser's en-GB"
