# Embed Theseus

Note: this is experimental, there are some display issues that still need to be fixed.

There are two links you need, the stylesheet

```html
<link rel="stylesheet" href="https://theseusviewer.org/embed/theseus-viewer.css" />
```

and the script + mounting

```html
<script type="module">
  import { mountTheseusEmbed } from "https://theseusviewer.org/embed/theseus-viewer.js";

  mountTheseusEmbed("#remote-embed", {
    theme: "dark",
    manifestUrl: "https://view.nls.uk/manifest/7445/74457611/manifest.json",
  });
</script>
```

For styling you will need to make sure the container that you mount is a flex container with a defined height and width. If you want to style the root container you can target: `div[data-theseus-embed-root]`.

<details>
<summary>Example HTML</summary>

```html
<!doctype html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>Theseus Viewer - Embed Demo</title>
    <link rel="stylesheet" href="https://theseusviewer.org/embed/theseus-viewer.css" />
    <style>
      html {
        background: #222;
      }
      body {
        margin: 0;
        background: #222;
        height: 100vh;
        width: 100vw;
        display: flex;
        overflow: hidden;
        flex-direction: column;
      }
      .embed-target {
        display: flex;
        padding: 0 10px 10px 10px;
        width: 100%;
        box-sizing: border-box;
        flex: 1;
      }
      div[data-theseus-embed-root] {
        border-radius: 10px;
        overflow: hidden;
        background: #000;
      }
    </style>
  </head>
  <body>
    <div class="embed-target" id="remote-embed"></div>

    <script type="module">
      import { mountTheseusEmbed } from "https://theseusviewer.org/embed/theseus-viewer.js";

      mountTheseusEmbed("#remote-embed", {
        theme: "dark",
        manifestUrl: "https://view.nls.uk/manifest/7445/74457611/manifest.json",
      });
    </script>
  </body>
</html>
```

</details>
