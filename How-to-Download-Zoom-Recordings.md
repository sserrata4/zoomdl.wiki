# Overview

> The following tutorial will walk you through downloading zoom recordings.

## Exporting your `cookies.txt`

1. Install the [Get cookies.txt](https://chrome.google.com/webstore/detail/get-cookiestxt/bgaddhkoddajcdgocldbbfleckgcbcid?hl=en) Chrome extension.
2. Visit one of the Zoom recording URLs and, when prompted to authenticate, login via SSO using your organizational credentials.
3. After logging in click the `Get cookies.txt` extension in your Chrome toolbar.
4. Finally, click the blue `Export` button and save your cookies.txt file (ideally to the same directory as `zoomdl`).

## High-level steps

1. Compile/build `zoomdl` binary.
2. Create file with recording URLs, one URL per line, e.g. `video_urls.txt`.
3. Run the following script to loop through URLs and download `MP4` and transcript `TXT` files:

```bash
while read line; do ./zoomdl -d -u $line --cookies path/to/your/cookies.txt --save-transcript txt; done < video_urls.txt
``` 