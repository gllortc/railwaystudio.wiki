# Project structure

* Applications
    * `\RailwayStudio`: Main application
* Plugins
    * `\plugins\Commons`: Common controls plugin for sharing components with other plugins
    * `\plugins\Collection`: Model collection manager
    * `\plugins\Control`: Model railroad control
* Libraries
    * `\libraries\OTC.Core`: Model railroad domain, business objects and ORM (using SQLite)
    * `\libraries\OTC.UI`: WinForms controls for OTC.Core
* Themes
    * `\themes\OTC.Theme.SpDrS60.SVG`: Official RailwayStudio switchboards representation theme (used by `OTC.UI`)
* Systems
    * `\systems\OTC.System.XpressNet`: Implementation of the **Lenz XpressNet** digital systems
