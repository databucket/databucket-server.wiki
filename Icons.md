# Defining icons in the project
### Required user role: ADMIN

Creating icons is optional. Wherever you choose an icon in the project settings, you can use one of the built-in [Material Icons](https://fonts.google.com/icons?selected=Material+Icons) (by name, optionally with a colour) or a custom SVG icon from the **Icons** tab.

Custom icons can be used for:
* **buckets** (the **Icon** field, see [Buckets](https://github.com/databucket/databucket-server/wiki/Buckets)),
* **enum items** (the **Icon** field, see [Enums](https://github.com/databucket/databucket-server/wiki/Enums)).

### Choosing an icon
Edit a bucket or an item of an enum and click its icon. The window has:
* **Color** - a palette; the first circle is the colour of the theme, the last one any other colour (a picker or a code, e.g. `#1e88e5`),
* **Project icons** - the icons of this project, from **Settings → Icons**,
* **Material icons** - the built-in ones; for an icon that isn't in the list type its name (**More icons...** opens the whole set).

The previews show the icon in light mode, in dark mode and in the bar. Only **Save** takes the choice; **Cancel**, **Esc** and a click beside the window leave the icon as it was.

### Adding icons
1. Open **Settings → Icons** and click **Add**.
2. In **Load**, choose where the picture comes from:
   * **Material** - one of the built-in Material icons, with a search,
   * **Shape** - a shape of the library (outlined or filled),
   * **File** - an SVG file.
3. Optionally add texts above, in the center of or below the picture (font, size, cut out), give the icon a name and **Save**.

A file that can't be used is refused with the reason, e.g. `It isn't an SVG file`.

**Any size.** An icon can have any size or `viewBox` (e.g. 16×16, 24×24, 512×512): it is scaled to the size of the place it is shown in. SVG files exported from Inkscape or Illustrator and icons from icon sets (Material, Font Awesome, Bootstrap, Lucide…) can be used as they are.

**Colour.** Icons are drawn in the current theme colour, or in the colour selected for the bucket or enum item. A single colour set on the whole icon in the file (e.g. `fill="#5f6368"`) is removed, so that the icon takes the theme colour like the built-in icons. Outlined icons (`fill="none" stroke="currentColor"`) keep their outlines. Colours of parts inside the icon stay, so multi-coloured icons keep their colours, also those an editor such as Adobe Illustrator keeps as classes in a `<style>` (`.st0{fill:#E30613}`): they are written to the shapes when the file is loaded. Icons built of a `<symbol>` and `<use>` (common in icon sets) work too.

**Limits.** An icon may only draw a picture: scripts, links, styles, embedded or external images, foreign content and references to external resources are removed when the file is loaded, and refused when an icon is saved through the API. An icon can have at most 32 KB.

### Icon fields: 
* **Image** - preview of the icon, also as it looks in light mode, in dark mode and in the bar
* **Used in** - the buckets and enums with this icon
* **Name** - icon name (3-200 characters)
* **Created by** - creator name
* **Created at** - creation date and time
* **Modified by** - last modifier
* **Modified at** - last modification date and time

A bucket or an enum item keeps its own copy of the selected icon, so changing or removing an icon in this tab doesn't change the buckets and enum items that already use it.

The icons of a project are part of its exported dataset (see [Project management](https://github.com/databucket/databucket-server/wiki/Manage-projects)).
