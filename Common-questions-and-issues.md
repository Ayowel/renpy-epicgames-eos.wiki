<details>
<summary>How can I ensure that the Epic Games integration works as intended ?</summary>
<br />

On Windows, you should be able to press `SHIFT` + `F3` in game to display the Epic Games Overlay.
If the overlay does not appear, something went wrong.
Check the logs for details and verify the values you set for epic in your configuration.

On MAC/Linux, open the file `log.txt` in the game's root directory and look for lines containing `LogEOS` - those are logs from the extension (`LogEOSRenpy`) or from the SDK (all other logs).
A successfull start should contain lines looking like the following:

```log
[300] LogEOSRenpy - Started Epic Online Services v1.16.1-27379709 with status 3
[400] LogEOSRenpy - Connected user 0123456789abcdef0123456789abcde
[200] LogEOSRenpy - Done loading 1 achievements
```

</details>
<details>
<summary>I don't have the Epic Games Overlay when running the game from Ren'Py</summary>
<br />

The overlay requires to run windows and a development setup when running the game out of the store.
Follow the steps provided under `Epic SDK game development` in the README.

</details>
<details>
<summary>The extension does not work when I create a release build</summary>
<br />

Check your Ren'Py version: In Ren'Py 8.3.0 to 8.3.2, `.rpe` extensions were temporarily removed from release builds. Update to a later or earlier Ren'Py version to avoid this problem. If you can't/don't want to, you also may add the following lines to a `.rpy` file in your game to remove the distribution ignore from your game:

```py
init python in build:
    early_base_patterns = [*filter(lambda x: '.rpe' not in x[0], early_base_patterns)]
```

If your Ren'Py version is OK, make sure that your `build.classify` configuration did not remove some of the files used by the extension from the release build and that you have the `build.classify` calls recommended in the extension's README in your game.
</details>
<details>
<summary>The login succeeds but unlocking achievements fails</summary>
<br />

If the connection succeeds but no achievement is unlocked and no error appears in `log.txt`:

1. Make sure to remove all persistent game data before testing (in case the achievement is already granted locally)
2. Check the implementation of achievements, it should look like the section in green and not like the one in red:

```patch
-if not achievement.has('my_achievement'):
-    $ achievement.grant('my_achievement')
+$ achievement.grant('my_achievement')
```

If it looks like the first section, either update your code or make sure that the achievement is not already granted locally by opening the developer console (SHIFT + O) and typing `achievement.has('my_achievement')`.
If the achievement is already granted, clear it with `achievement.clear('my_achievement')` and ensure that the value of `achievement.has('my_achievement')` is now `False`.

3. If your code is up-to-date and/or the achievement is still considered granted event after trying to clear it, it may still be granted within Epic Games's system, in which case follow the steps provided in the section `Achievements granted once stay granted even after clearing them` to clear them.

</details>
<details>
<summary>Achievements granted once stay granted even after clearing them</summary>
<br />

Unfortunately, Epic Games' API does not allow to clear achievements, so you will have to clear them manually during development. To do so:

* In your game's directory:
  * Open the file `log.txt`
  * Look for the line `LogEOSRenpy - Connected user`
  * Note/copy the PUID for the connected user (ex: `0123456789abcdef0123456789abcde`)
* In the Epic Games Dev portal:
  * Access your product's page
  * In the tab `Game Services` -> `Progression` -> `Achievements`:
    * Press the button `Product user search`
    * Copy the PUID in the search field and press `Search`
    * Select all achievements and press `Reset`
  * If some of your achievements use stats:
    * Access the tab `Game Services` -> `Progression` -> `Stats`
    * Press the button `Reset Player Stats`
    * Copy the PUID in the search field and press `Search`
    * Select all stats and press `Reset`
</details>
<details>
<summary>What should I do to be allowed to use the extension?</summary>
<br />

The extension is free & open source, you don't have to do anything.

If you want, you may:

* Sponsor the developer on [ko-fi](https://ko-fi.com/Ayowel)
* Credit the extension in your game

</details>