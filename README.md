# XONOVA Community Presets

Presets for **[XONOVA](https://github.com/Antik79/xonova-releases)**, the free wavetable synth by MBSS, shared
by the people who play it. One folder per creator.

| Collection | By |
|---|---|
| [DEDKOB](DEDKOB/) | ant1k |
| [Monkey Business](Monkey%20Business/) | Monkey Business Soundsystem |

## Playing them

There is nothing to download by hand. This repository is built into XONOVA as the **XONOVA Community** library
(XONOVA 0.3.0-beta.2 or newer):

1. Open the preset browser and pick **XONOVA Community** (or one of its collections) in the **Source** list.
2. New presets arrive by themselves: XONOVA checks for changes once a day, and whenever you open
   **Libraries…** in the browser (**Refresh** there checks right away).
3. Like a preset? Save it as your own to change it. Library presets are read-only.

In **Libraries…** you can switch the whole community library or a single collection off. XONOVA keeps a copy,
so the presets also work offline. A preset made with a newer XONOVA than yours is marked **needs update**.

More about libraries in the [XONOVA manual](https://antik79.github.io/xonova-docs/).

## Sharing your own presets

1. **Make your presets in XONOVA** and save them (**Save current sound…**) with a name, a category, a few tags,
   your name as author and a comment on how to play them. All of it shows in the browser and is searchable.
2. **Find the files:** right-click a preset in the browser and choose **Show file**.
3. **Fork this repository** and add a folder named after you or your crew, with your `.xnpreset` files in it.
   Subfolders inside it are fine; XONOVA finds every preset in your folder.
4. **Add a `library.json`** to your folder, so the browser shows who you are (optional, but nice):

   ```json
   {
     "format": 1,
     "name": "Your Collection",
     "author": "Your Name",
     "description": "What these presets are about.",
     "link": "https://your-site.example"
   }
   ```

   | Field | |
   |---|---|
   | `format` | Always `1` |
   | `name` | The collection's name in the browser (up to 80 characters; default: the folder name) |
   | `author` | Shown as "by …" (up to 80 characters) |
   | `description` | One or two sentences (up to 400 characters) |
   | `link` | Your website or page, `https://…` (optional) |

5. **Open a pull request.** Once it's merged, everyone's XONOVA picks your presets up.

### Before you send them

- Only share presets you made yourself, with wavetables you're allowed to share: an imported wavetable is
  stored inside the preset file.
- Load each preset once in the latest XONOVA and give it a level that sits with the factory presets.
- Keep to your own folder; changes to someone else's collection need their OK.
- XONOVA only reads `.xnpreset` and `library.json` files. A preset file can be up to 2 MB.

## Just want to share with a friend?

You don't need this repository for that. In XONOVA's preset browser, **Copy share code** turns the selected
preset into a short text to paste into a chat; your friend clicks **Paste preset**. A shared folder (Dropbox,
Google Drive, Syncthing, …) or your own public GitHub repository can also be added as a library under
**Libraries… → Add library…**.
