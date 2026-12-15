# AdMob app-ads.txt setup

The publisher ID is derived from the matching app/ad unit IDs provided for all three apps. Compare the line in `app-ads.txt` with the exact personalized snippet in AdMob before verification.

Google uses the hostname of the developer website in the public store listing and checks its root `/app-ads.txt`. For `rmzn36.github.io` this means `https://rmzn36.github.io/app-ads.txt`, not the project subdirectory. This repository contains a source copy only. A public `Rmzn36/rmzn36.github.io` user-site repository with GitHub Pages enabled must serve the same file at its root (or the root URL must redirect to the file). Keep all existing privacy links intact. Add the developer website URL to each public Play Store listing and link each app in AdMob. The exact file and live URL must be verified before requesting review. Do not generate artificial live ad requests or click your own ads.

Official guidance: https://support.google.com/admob/answer/9363762
