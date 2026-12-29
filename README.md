# snowcreeksoftware/minion

Homebrew tap for [Minion](https://snowcreeksoftware.com/minion). Cask downloads come from [snowcreeksoftware/minion](https://github.com/snowcreeksoftware/minion) releases (copied from shaunsauve on each release). This tap only holds the recipe.

```
brew tap snowcreeksoftware/minion
brew install --cask minion
```

Fully qualified if the short token is refused: `brew install --cask snowcreeksoftware/minion/minion`. Homebrew 6 may ask you to `brew trust` this tap first.

Upgrade with `brew upgrade --cask minion`. This copy does not self-update.

Builds are not signed or notarized. After install, open Minion from Applications, then **System Settings → Privacy & Security → Open Anyway**. Once per version.

The recipe in this tap is a copy of `Casks/minion.rb` in the product repo. Bump both when a release ships.
