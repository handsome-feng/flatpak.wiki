Planning and design pages for a build and distribution service for Flatpak. This is very similar to the [Flathub](https://github.com/flathub/flathub/wiki) initiative.

Long writeup with background and motivation: https://lists.freedesktop.org/archives/xdg-app/2016-August/000378.html

## High-level goals

 * Allow developers to build their apps using an online service
 * Allow developers to conveniently distribute their apps without having to maintain their own repository
 * Allow users to find all the latest Flatpak apps from one place
 * Provide users with a trusted source for apps: no malicious apps, expectation that all apps are official and from the application author.

## UX Design

 * [Goals and workflows](Flathub-Goals)
 * [Relevant Art](Flathub-Relevant-Art)
 * [Jorge García Oncins's Linux App Store Proposal](https://drive.google.com/file/d/0B-021DnJVTcZSXNyQWFZS0JDYmc/view)

## Technical Design

 * [Owen Taylor's architecture notes](https://docs.google.com/document/d/1aq6ZT1neJbWwjR94GaVjay0QMGsF7hBh7rlocisYT9k/edit?usp=sharing)
 * [Thoughs on versioning](https://docs.google.com/document/d/11c3lVf0bqPYESdWXhAf2Eo5IIAWzo28J0qpQ9-knys0/edit?usp=sharing)
 * [Initial braindump on requirements](https://docs.google.com/document/d/1XN6Guk2au02d3a-WYLwoYU8K41Py6cUkH3laokQZ-rQ/edit)

## Resources

*     How many machines / vms do we need for this ?
*     How much bandwidth do we expect this will need ?
*     Do we need per-user quotas and / or other mechanisms to prevent abuse ?
*     Who do we need to contact for access to machines ? Alex knows the current build machines for flatpak / continuous 
*     What about ongoing monitoring / maintenance ? How does this work for continuous and the current flatpak build infrastructure ? 

## Naming conventions

* Source branches will be named source/APP_ID/BRANCH
* json files should be required to be named APP_ID.json

## Build system considerations

* vms per user ? per build ?
