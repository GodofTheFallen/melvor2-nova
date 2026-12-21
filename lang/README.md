# Translating Nova

Nova's own words can be shown in any language. Each language is one file that a player writes. Names from the game (items, skills,
monsters, places) already come from the game in its language, so you only translate Nova's text.

## What a language file is

`en.json` lists every line Nova shows, English on both sides:

```json
"Plan Something": "Plan Something",
"{0} of {1} fights are safe for you": "{0} of {1} fights are safe for you",
```

A translation is a copy where the right side is in your language:

```json
"_language": "Deutsch",
"Plan Something": "Etwas planen",
"{0} of {1} fights are safe for you": "{0} von {1} Kämpfen sind für dich sicher",
```

## Steps

1. Copy `en.json` (here, or in your game's `mods\Nova\lang\` folder) and name the copy with your language's code: `de.json`, `fr.json`, `zh-CN.json`, `pt-BR.json`, and so on.
2. Set `"_language"` to your language's name in your language (`"Deutsch"`, `"Français"`, `"简体中文"`). This is the name in Nova's list.
3. Replace the right side of each line. Leave the left side exactly as it is: it's how Nova finds the line.
4. Put the file in your game's `mods\Nova\lang\` folder.
5. In the game (Nova 0.2.3 or newer) open **Nova › Settings › Language** and pick your language. When you edit the file, pick it again to see the changes.

You don't have to finish. A line you leave English, or leave empty (`""`), shows in English. A half-done file is still useful.

## Rules for a line

- **Keep `{0}`, `{1}`, `{2}`.** A number or a name goes there (`{0} fights` might show as `27 fights`). You can move them
  (`"{1}: {0}"`). You may leave one out where your language doesn't need it: in `{0} item{1}` the `{1}` is the English
  plural "s", so `"{0} 件物品"` is right. A line with a `{…}` the English doesn't have is skipped and stays English.
- **Keep `{Names}` in formulas** (Guide lines such as `({BaseXp} + {FlatXPGained})`): they're the game's own stat names.
- **Keep `\n`.** It starts a new line. In tooltips, the first line is the title.
- **Keep symbols** such as `·`, `›`, `✓`, `▶` and `×`. They're part of the layout.
- **Watch the length.** Buttons and tabs have little room. A short word is better than a long exact one.
- **Leave the name Nova as it is.**
- Lines starting with `_` are notes, not text on screen. Only `_language` (and `_translators`, if you want credit) belong in your file.

## Which language Nova uses

Nova follows the game's language when there's a file for it (the game's Simplified Chinese uses `zh-CN.json` and Traditional `zh-TW.json`, else any `zh-…` file). Settings › Language can
pick another one, or English.

## Sending it in

Open an issue (or a pull request) on Nova's GitHub page with your file attached. Say which game version you translated against.
When Nova adds new lines, `en.json` gets them; lines you haven't translated yet show in English until you do.
