# SugarSaver
A more efficient save system for SugarCube 2 games. It works by changing the `SugarCube.State.expiry` array into a more compact value system. It can be used in a more lax version or an heavier one.

## Lite Mode vs Normal Mode:
Lite mode maintains the `visited()` functionality in the Story. This results in a slightly larger save file and can still result in severe bloat in large scale games like Life Simulators. Normal mode is stricter and uses its own versions of the `visited()` function.

## Installation:
1) Copy paste the SugarSaver.js file into the Story JavaScript passage.
2) Add the SugarSaverWidget code in a `widget` tagged passage
3) Call the `<<SugarSaver>>` macro in the `StoryCaption` passage

## General Information:
SugarSaver runs against the `Config.history.maxStates` config which can be changed by setting it to a different value within the Story JavaScript. Its default value in 40. If you do not use the back/forward arrows you can save this value to 1.

## How to Use (Lite Mode):
1) Set `setup.SugarSaver.lite` to `true` (It is set as `true` by default)
2) Mark excluded passages with the `ignoreSugarSaver` tag or write them in the `setup.SugarSaver.exclude` array. You can also use custom tags by listing them in the `setup.SugarSaver.excludeTag` array instead.

## How to Use (Normal Mode):
1) Set `setup.SugarSaver.lite` to `false`
2) Set `setup.SugarSaver.excludeTag` and/or `setup.SugarSaver.exclude` array with passage tags or names respectively. Those tags will be hard deleted, which is perfect for menus.
3) Mark passages you want to count multiple times with the `visit`
4) In order to use the light weight version of the `visited()` , call the `setup.visit(passageName)` function.
5) If for some reason, you want to deduct visits, the `setup.forgetVisits(passageName, amount)` can be used. If no amount is specified, it will forget all visits.
6) Additionally, you can add visits using the `setup.addVisits(passageName, amount)` to add visits

## Natural Stupidity Disclosure:
SugarSaver is 100% made via my own two neurons. No AI tools were used to make this piece of software. Any bugs, shortcomings or questionable coding practices are a result of me being an amateur programmer with very limited skills in JavaScript.
