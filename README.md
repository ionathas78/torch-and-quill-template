# Torch & Quill Adventure Template

**Ariadne’s Thread** is a system-neutral adventure beneath Knossos. A red cord is tied to the gate. Two ways around the upper galleries meet at the stair, and the Minotaur waits in the deep labyrinth.

## Play Ariadne’s Thread

Open this repository’s GitHub Pages site and select **Open GM display**. The launch page passes the hosted adventure manifest to the shared display. Tap a shadow to reveal it. Tap an explored tile to inspect it. The **Show players** control is available for screen sharing.

Start at the Bronze Gate. Ariadne asks the party to find a missing prisoner and return before the gate is shut at dusk. The prisoner is hiding on the dry ledge of the cistern and fears crossing the chamber above without an escort. The Minotaur can be bargained with. It wants the door opened and a way out of Knossos. Give the players a moment to decide how much of that promise they can keep.

Drop pins at the turns as the party carries the spool. On the way back, let the party follow the thread or take the other branch if circumstances change. The pin at the gate is a fixed landmark.

<details>
<summary>GM examples for this adventure</summary>

- In **Jar Walk**, long-press or right-click the explored tile and reveal the **Pivoting Jar Screen**. The hidden door opens onto the Oil Recess, which also has an ordinary entrance from the Oil Passage.
- In the **Cistern**, reveal the **Cistern Drain** to uncover a hidden route to the Minotaur’s Chamber. The ordinary route through Horn Passage stays available. Even after exploring both ends, only the entrance used to reveal the secret appears as Fog.
- The **Jar Gallery**, **Cistern**, and **Minotaur** demonstrate authored GM notes for treasure, a keyed encounter, and monster population. The **Cistern Encounter** room token is fixed and can carry its own session notes. The Jar Gallery’s **Rings and Silver Seal** sticker has its own image and can be moved or removed when the party takes it.
- Reveal **Horn Passage** to see **Bronze Horn** above GM Notes. Move a Party or PC token onto the tile to see the trigger alert. **Close** dismisses the alert. Inspect and edit the trap to change its state.

</details>

The upper floor has a 20% wandering-monster chance and a sample table. Right-click or hold an explored tile and choose **Check for wandering monsters**. Set `wanderingMonsters.chance` and optional `wanderingMonsters.table` on a floor to author your own results.

## Make an adventure

1. Use **Use this template** on GitHub and give the new repo a name.
2. Edit `adventure.json`. Set a new adventure ID and title. Define each floor’s size, ingress, and tiles. Tile coordinates use `[left, top, width, height]`. Tiles sharing an edge connect automatically. Use `links` for stairs and other connections that cross a gap.
3. Write a description for every tile. Store images in `images/` and reference them relative to the manifest. Give each room its own illustration and alt text. Set `corridorImage` for shared corridor art or add an image to a particular tile.
4. Set starting tokens in `entities` with their starting tile IDs. Use `party` and `monster` for movable tokens, and `room` for a fixed keyed location. Add a `gmNotes` string to a tile or token for prepared treasure, populations, and encounters. The display puts those notes above the editable session notes. Give a token its own `image` and `imageAlt` just as you would a tile, or define those fields once per type in the top-level `markerImages` object. Ariadne’s Thread includes shared Party and Monster art, plus individual images for the Minotaur and Cistern Encounter. Set `fixed: true` for landmarks that stay put. A trap uses `type: "trap"`, an optional `trigger` string, and an optional `trapState` of `armed`, `disarmed`, or `sprung`.
5. To author secret routes, add entries to `secrets` with an `id`, a `name`, and a `path` of ordered tile IDs. Two endpoints define a door. Add initially unexplored corridor tiles between the endpoints for a passage. Update the title, introduction, and cover art in `index.html`.
6. In **Settings → Pages**, publish from your default branch and the repository root. Open the published landing page and launch the display. Check the first reveal, one cross-floor link, and a room illustration.

The display saves each session in your browser by manifest URL and adventure ID. Adventure descriptions, artwork, and authored GM notes are publicly served with the site. Use session notes for details you want to keep out of the public manifest.

The map, text, and illustrations in this example are original to the template, based on the ancient myth of Theseus, Ariadne, and the Minotaur.
