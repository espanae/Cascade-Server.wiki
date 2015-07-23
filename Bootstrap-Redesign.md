## Layouts
### Homepage
  * Template

### Thin-Wide-Thin
  * Template: "Standard Bootstrap Page"

### Thin-Wide
  * Modified template
    * `<system-region name="CASCADE-METADATA"/>`
    * `<div id="second">`
    * `<aside id="third">`
  * Layout.xsl
    * Replaces `<div>`, `<aside>` ids with the bootstrap class that corresponds with ColumnLayout.

### Wide
  * Modified template
    * Moved `<div>` into Navigation Contextual.xsl