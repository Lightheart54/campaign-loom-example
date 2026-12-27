# The Empty Ferry

A small, finished example campaign for GM Studio. Everything in it is made up for this example: the town, the people, the players' names and the dates.

**Players, stop here.** The files hold the GM's secrets.

## The story

A ferry comes in at night with its lamp lit and nobody aboard. The ferry keeper says she was asleep. Across the river is a village that drowned twelve years ago, and its bell has started to ring.

Two sessions have been played and debriefed. The third, *Low water*, is planned and ready to run.

## Open it in the app

You need [GM Studio](https://github.com/Lightheart54/gm-studio) and its `library` folder, which sits inside the app's folder. GM Studio's own repository is private for now, so that link only works if you've been given access. Without it, you can still read the files here as plain text.

To try things out and change nothing, clone the example into `library`, then start a throwaway copy from the app's folder:

```
git clone https://github.com/Lightheart54/gm-studio-example library/gm-studio-example
dotnet run --project app --launch-profile example
```

It opens at http://localhost:5211. Each start is a fresh copy, and it is deleted when the app stops.

To keep your changes, fork this repository and clone your fork into `library` instead. Then start the app as usual and choose **The Empty Ferry** in the list. Sync sends your changes to your fork. A fork of a public repository is public too, so don't put a real campaign's secrets in it.

## What to look at

| To see | Open |
|:--|:--|
| A session ready to run: four scenes, secrets, a cast and a stat block | *Low water*, then **At the table** |
| A scene from Claude that the GM hasn't answered yet | *Low water*, the Scenes step |
| A finished debrief with every outcome: happened, happened differently, not yet and dropped | *The marsh side* |
| A passage that became working canon, crossed out and linked both ways | *Cass Reed*, October 14 |
| A passage that became prep, in an entry with a picture | *The bell under the water*, October 28 |
| Canon marked before play, with its flag | *Cass Reed*: where she was born |
| Something that happened but the party doesn't know | *Cass Reed*: the lamp signal |
| A lie. That she said it is canon, and the truth is a separate entry | *Cass Reed*: being asleep, and cutting the rope |
| Prep that needs another look, because what it was built on changed | *Old Hob* |
| Prep saved for later | *Greywater*: the reedback's nest |
| Dropped entries | *Old Hob* and *The empty ferry* |
| A link to a page that doesn't exist yet | *The Heron Inn*, on *Cass Reed* |
| A page color too dark to read, which the app lightens | *Bran* |
| A field the GM added | *Cass Reed*: voice |
| Quiet, finished and open stories | *The missing lamp oil*, *The toll quarrel*, and the rest |

The oddities in this list are there on purpose, so please keep them. The app's tests rely on some of them.

## The files

| Where | What |
|:--|:--|
| `threads/` | Stories, characters, maps, handouts and other pages |
| `sessions/` | The three sessions |
| `entries/` | Everything written about them, one file each |
| `images/` | Pictures |
| `topics.md` | The folders in the left column |

## License

[CC0 1.0](LICENSE). Use, change and share any of it, for anything, without asking or giving credit. That covers the text, the picture and the made-up names. GM Studio itself is a separate project and isn't covered.

It was written with Claude, as an example for GM Studio.
