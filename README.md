# notion-assets

Image assets embedded in Notion docs. Files in this repo are referenced
from Notion pages via permanent `raw.githubusercontent.com` URLs.

## Layout

```
<topic>/<descriptive-name>.png
```

One folder per project / topic. Filenames should be descriptive so the
embed caption and the file URL match.

## Embedding pattern

In a Notion page, use Notion markdown:

```
![Caption text](https://raw.githubusercontent.com/zeyiliao-neocognition/notion-assets/main/<topic>/<file>.png)
```

`raw.githubusercontent.com` URLs are CDN-served and permanent for the
lifetime of the file in the repo. Do not delete a file once it's
embedded somewhere.

## Topics

- `homo-feature/` — training-example visualizations for the
  homogeneous-feature grounding study (single-box / multi-box).
