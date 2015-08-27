
AppDir: executable dir

AppFontsDir: `QStandardPaths::writableLocation(QStandardPaths::DataLocation)+"/fonts"` or `QDesktopServices::storageLocation(QDesktopServices::DataLocation)+"/fonts"`. The value may vary from different Qt versions.

FontsDir: `QStandardPaths::standardLocations(QStandardPaths::FontsLocation).first()` or `QDesktopServices::storageLocation(QDesktopServices::FontsLocation)`. Usually it's system fonts dir and not writable

## Default Font and Fonts Dir Look Up



