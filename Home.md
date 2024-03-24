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
* As much as possible - single codebase across all platforms

## Desired Features

* support 'normal' email client features such as read, reply, forward, print, save, etc.
* act as a local email server supporting (pop, smtp, and imap) - similar to paclink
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
* Ability to manage remotely - RF and Internet
* Export/Import all or partial settings
* Automate support request prep - system config, logs, etc. 
* Online help system (wiki?) that is mirrored to clients initially during installation and then when changes are detected

## Development Tool Ideas
* Javascript, HTML, CSS, other (for UI)
* [Svelte](https://svelte.dev/)
* [Angular](https://angular.io/) may be a good choice for UI development
* [Backbone.js](https://backbonejs.org/) is another

## Backend
* [SQLite](https://www.sqlite.org/)
* [Flask](https://flask.palletsprojects.com/en/2.3.x/)
* [Django](https://www.djangoproject.com/)

## Notes
* Embedded web server - some possible candidates
   * [Flask](https://flask.palletsprojects.com/en/2.3.x/) **web server not suitable for production**
   * [Gunicorn](https://gunicorn.org/) **No windows support**
   * [Waitress](https://flask.palletsprojects.com/en/2.3.x/deploying/waitress/)

