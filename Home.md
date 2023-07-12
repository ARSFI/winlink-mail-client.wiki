# An Open Source Winlink Mail Client

## Design Goals

* Cross platform
* Easy to setup and use
* Use standard/accepted UI design practices
* Separation between UI and business logic
* Web browser GUI 
* Support Google Chrome, Apple Safari, Microsoft Edge, and Mozilla Firefox
* Modular - mail client, modems, radio control, etc.
* Make use of existing open source libraries such as [Hamlib](https://github.com/Hamlib/Hamlib)
* UI elements that are not applicable to the current activity should be disabled or hidden

## Desired Features

* support 'normal' email client features such as read, reply, forward, print, save, etc.
* spell check
* ability to search and filter mail messages
* support keyboard shortcuts for menu and other UI elements
* support for forms
* export/import messages
* support winlink catalog
* support grib files
* support user defined mail folders
* support drag-and-drop between folders
* support group addresses
* support radio-only and peer-to-peer
* support for multiple languages in the UI
* honor decimal separator based on system locale or config settings (period vs. comma)
* ability to show message list with messages from multiple accounts [#003](../issues/3)
* (From [#007](../issues/7)) Lower overhead way of sending/receiving Winlink Forms
* Multiple profile support (i.e. one profile for home and another for portable) [#005](../issues/5)
    * Prefer dynamic switching while app is running, but command line switch is also acceptable
* Mode support:
    * PACTOR (including [rig control, #008](../issues/8) through the modem)
    * Packet
    * ARDOP
    * VARA (HF/FM)
    * Potential future modes (ex: [FreeDATA](https://freedata.app/))

## Development Tool Ideas

* Javascript, HTML, CSS, other (for UI)
* [Angular](https://angular.io/) may be a good choice for UI development
* [Backbone.js](https://backbonejs.org/) is another
* [CKEditor 5](https://ckeditor.com/blog/best-wysiwyg-editor-for-angular-react/) is an editor that works nicely with Angular

## Notes

* Embedded web server - some possible candidates
   * https://github.com/unosquare/embedio
   * https://mongoose.ws/
   * For a Python app one of [these](https://geekflare.com/python-web-servers/) might be appropriate.


