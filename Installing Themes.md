# Installing Themes

**For *creating* themes, check out [Creating Themes]("/Creating Themes.md")**

This applies only to exporting HTML, as all other types don't have as many visual aspects. 

Installing the HTML themes is quite simple. Simply download the theme, move the theme into the `/themes/` folder, such that it looks like this `/themes/Theme Name/`. Then, in your .env file, set the theme name (`EXPORT_HTML_THEME`) to be the name of the folder. There is no need to build this code again, simply re-run the binary, it should export with the new theme :)
