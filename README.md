# Navigator Theme for DokuWiki

**Live Demo:** https://icontemp.com/wiki/navigator/

Navigator is a clean, modern, and intentionally minimal theme for DokuWiki based on the current default unit.  
It focuses on clarity, readability, and a calm visual rhythm—where content feels at home and navigation stays out of the way.

The theme includes the **NavigatorLabels** plugin, providing a lightweight vocabulary layer that lets administrators rename UI elements without modifying core files.

---

## Features

- **Calm layout:** Designed for long-form reading without visual noise  
- **Accessible typography:** Balanced spacing and legible fonts  
- **Responsive design:** Works on phones, tablets, and desktops  
- **Modular structure:** Easy to customize and extend  
- **Bundled plugin:** Built-in support for the NavigatorLabels plugin  
- **Clear separation:** Theme assets, configuration, and language files are neatly organized  
- **Mixed licensing:** MIT-licensed original work with bundled GPL components where required  

---

## Installation

### NOTE for Navigator updates:

Please backup your tempstyles_navigator.css file if you have written style rules in there. <br>
This file is normally empty. <br>
You may override it after the update. <br>
If you have changed layout colors via the configuration panel, <br>
please backup your Navigator **styles.ini** file to bring those colors back later.

### Install via Extension Manager (Recommended)

1. Go to **Admin → Extension Manager**
2. Search for **Navigator Template** by Tony de Araujo
3. Click **Install**

DokuWiki will automatically install:
- the **Navigator** template  
- the bundled **NavigatorLabels** plugin  

No manual steps are required.

4. In **Admin → Configuration → Template**, select:

   `navigator`

---

### Manual Installation (Alternative)

1. Download the latest release ZIP from GitHub  
2. Unzip it locally  
3. Upload the internal `navigator/` folder to:

   `<your_wiki>/lib/tpl/`

4. Upload the bundled `navigatorlabels/` plugin folder to:

   `<your_wiki>/lib/plugins/`

5. In **Admin → Configuration → Template**, select:

   `navigator`

---

### Optional: Rebuild the index

If you imported pages from another wiki, visit your bin folder and run the following command:

`php indexer.php -c`


### Activate the theme
- Go to **Admin → Configuration → Template**
- Select: `navigator`
- Save the configuration.


### About the NavigatorLabels Plugin

The NavigatorLabels plugin is bundled with the theme <br>
and installed automatically when using the Extension Manager.

It provides:

- multilingual sorting rules
- customizable vocabulary for the top bar
- helper functions used by the theme

The authoritative version will also be listed as a standalone plugin on DokuWiki.org and available at GitHub.

## Folder structure

- navigator/
  - css/              Theme stylesheets
  - conf/             Configuration defaults
  - fonts/            Bundled typefaces
  - images/           Theme images and icons
  - lang/             Language files
  - navigatorlabels/  Included plugin. Move it to the plugins folder.
  - LICENSE.txt       MIT license for original work
  - COPYING           GPL license for inherited components

## Licensing

Navigator is released under the MIT License for all original work.
Some bundled components are licensed under the GNU General Public License (GPL) as required by DokuWiki’s inheritance model.

See the included `LICENSE.txt` and `COPYING` files for full details.

## Contributing

Navigator is shaped by a single hand for now, to preserve its clarity and voice.  
Suggestions are welcome, and the project is open for anyone to fork and build upon.


## Releases

Stable versions are available on the GitHub Releases page, each with a ready‑to‑install ZIP package.

The `NavigatorLabels` plugin is bundled with the theme but it will be published independently as well.  
The theme and plugin releases submissions to DokuWiki.org will follow later this week.




