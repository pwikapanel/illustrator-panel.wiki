Svija does not support `JFIF` images because Illustrator neither links nor embeds them.

A page saved with a `JFIF` image will cause a `PNG` copy of the image to be created in the `SVG Files` folder.

The PNG image is:
1. too large (3.2MB vs 360K for the original `JFIF`)
2. in the wrong place in the file hierarchy (it should be in `Links`)