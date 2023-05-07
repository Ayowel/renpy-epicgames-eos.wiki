## Create achievements

* Go to https://dev.epicgames.com/portal/ to connect to your developer portal
  * Select the product to update in the left menu
  * Go to `Game Services` -> `Progression` -> `Achievements` in the left menu
  * Press `Create Achievement`
  * Press `Next` when prompted to create stats
  * Fill-in the achievement form and press `Create`
* In your ren'py project, where you declare your achievements:
  * Provide the Achievement ID as `epic` in your `achievement.register` call

:information_source: The ID that should be used in your game is the `Achievement ID` provided in the form/the `Achievement Name` visible in the achievements' page's table.

## Create stats

* Go to https://dev.epicgames.com/portal/ to connect to your developer portal
  * Select the product to update in the left menu
  * Go to `Game Services` -> `Progression` -> `Stats` in the left menu
  * Press `Create Achievement`
  * Press `Next` when prompted to create stats
  * Fill-in the stat form and press `Create`
* In your ren'py project, where you declare your achievements:
  * Provide the Stat ID as `epic_stat` in your `achievement.register` call.
  * Epic only supports integer stats, do not use floating values or they will be truncated
