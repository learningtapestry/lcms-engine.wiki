To make thumbnails generation work need to change policy for PDF to read at `/etc/ImageMagick-X/policy.xml`:

```xml
  <!-- disable ghostscript format types -->
  <policy domain="coder" rights="none" pattern="PS" />
  <policy domain="coder" rights="none" pattern="EPS" />
  <policy domain="coder" rights="none" pattern="XPS" />
  <!-- enable PDF read -->
  <policy domain="coder" rights="read" pattern="PDF" />
```