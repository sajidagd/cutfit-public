# cutfit-public

The public pages, styles, scripts and images of https://cutfit.net (the same files anyone can download from the website).
A job on the web server copies new versions from here to the site every 15 minutes.

The job only copies these file types: .html .css .js .svg .png .jpg .jpeg .webp .gif .ico .woff .woff2 .xml .txt,
and only into the site root, tools/, guides/ and assets/. It never copies PHP code, settings, .htaccess or private files.
Source and build scripts live in a private repository.
