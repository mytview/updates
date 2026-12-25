# MytView update feeds

A MytView app that is installed outside an app store looks here for new versions, at
`https://updates.mytview.com`. Each app reads one file, its own, and only to learn whether a
newer version exists. Nothing here is meant to be browsed.

A request for a feed carries the app's name and version and nothing else. The files are served
by GitHub Pages, so the request never reaches a server of ours.

- MytView: https://mytview.com
- The server's source: https://github.com/mytview/mytview-server
