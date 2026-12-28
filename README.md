# YouTrack Bearer Tasks for Rider: downloads

YouTrack 2026.3 rejects Basic authentication, but Rider's Issue Trackers plugin still uses it, so *Open Task* fails with
"Basic authentication is not supported" ([IJPL-264032](https://youtrack.jetbrains.com/issue/IJPL-264032)). This plugin adds a
**YouTrackBearer** server type: the built-in integration, signing in the way YouTrack expects.

This repository only holds the packages. It is a workaround. Uninstall it once JetBrains has fixed the issue.

## Install, with updates

Needs **Rider 2026.3** and the **Issue Trackers** plugin by JetBrains.

1. Settings > Plugins > gear icon > *Manage Plugin Repositories*
2. Add this address:

   ```
   https://github.com/KaanAltay-byte/rider-youtrack-bearer-releases/releases/latest/download/updatePlugins.xml
   ```

3. Search for "YouTrack Bearer Tasks" in the Marketplace tab, install and restart Rider.

**Already installed?** Add the address, open the plugin in the Installed tab and pick it under *Choose where to get updates from*.

**By hand:** download the `.jar` from the [latest release](https://github.com/KaanAltay-byte/rider-youtrack-bearer-releases/releases/latest),
then Settings > Plugins > gear icon > *Install Plugin from Disk*.

## Set up

1. Tools > Tasks > Servers > + > **YouTrackBearer**
2. Enter the server address, your user name and a permanent token. An empty user name gives an empty task list without an error.
3. Remove the old YouTrack entry, it keeps failing.

The token is sent only to that server and kept in Rider's password storage.
