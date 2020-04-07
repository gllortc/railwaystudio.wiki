![](docs/Images/railwaystudio.png)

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

## Dependences

* Microsoft .NET Framework 4.5
* [SVG 2.0.3](https://www.nuget.org/packages/svg)
* [XpressNetLib 0.1.4195.39796](http://xpressnetlib.brozek.org)
* [System.Data.SQLite 1.0.106.0](https://www.nuget.org/packages/System.Data.SQLite/)