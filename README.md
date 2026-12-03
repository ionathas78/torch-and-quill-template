# Torch & Quill Adventure Template

**Ariadne’s Thread** is a system-neutral adventure beneath Knossos. A red cord is tied to the gate. Two ways around the upper galleries meet at the stair, and the Minotaur waits in the deep labyrinth.

## Play Ariadne’s Thread

Open this repository’s GitHub Pages site and select **Open GM display**. The launch page passes the hosted adventure manifest to the shared display. Tap a shadow to reveal it. Tap an explored tile to inspect it. The **Show players** control is available for screen sharing.

Start at the Bronze Gate. Ariadne asks the party to find a missing prisoner and return before the gate is shut at dusk. The prisoner is hiding on the dry ledge of the cistern and fears crossing the chamber above without an escort. The Minotaur can be bargained with. It wants the door opened and a way out of Knossos. Give the players a moment to decide how much of that promise they can keep.

Drop pins at the turns as the party carries the spool. On the way back, let the party follow the thread or take the other branch if circumstances change. The pin at the gate is a fixed landmark.

<details>
<summary>GM examples for this adventure</summary>

- The opening gives the party the spindle. **Exit** at the Bronze Gate plays the dusk scene and leaves room for the GM to say who made it out.
- In **Jar Walk**, long-press or right-click the explored tile and reveal the **Pivoting Jar Screen**. The hidden door opens onto the Oil Recess, which also has an ordinary entrance from the Oil Passage.
- In the **Cistern**, reveal the **Cistern Drain** to uncover a hidden route to the Minotaur’s Chamber. The ordinary route through Horn Passage stays available. Even after exploring both ends, only the entrance used to reveal the secret appears as Fog.
- The **Jar Gallery**, **Cistern**, and **Minotaur** demonstrate authored GM notes for treasure, a keyed encounter, and monster population. The **Cistern Encounter** room token is fixed and can carry its own session notes. The Jar Gallery’s **Rings and Silver Seal** sticker has its own image and can be moved or removed when the party takes it.
- In **Horn Passage**, inspect the **Bronze Horn** for disarm and trigger options. If it sounds, use **Record that the Bronze Horn sounded** in the location actions to change what the party sees in the Minotaur’s chamber.
- In the **Cistern**, play **A Tap from the Ledge** once the prisoner accepts an escort. Use **Mark the prisoner rescued** after they leave the ledge. The rescue scene and flag are separate GM actions, each with its own Undo entry.
- If the party strikes a bargain with the **Minotaur**, use **Record the bargain** to change the chamber description. If the party defeats it instead, **Defeat Monster** records a bronze key as loot. The adventure leaves XP to your game system.

</details>

The upper floor has a 20% wandering-monster chance and a sample table. Right-click or hold an explored tile and choose **Check for wandering monsters**. Set `wanderingMonsters.chance` and optional `wanderingMonsters.table` on a floor to author your own results.

## Make an adventure

### 1. Start in the new repository

Create the destination with **Use this template** if it does not exist yet. The steps below call the destination `my-dungeon`. Use the actual repository owner and name in the clone URL. The launcher expects **`adventure.json` at the repository root**, with relative artwork under `images/`.

Use Node.js 22 or newer and Git for the constructor workflow. Clone the display beside the destination to get the constructors and their matching validator.

```sh
git clone https://github.com/OWNER/my-dungeon.git
git clone https://github.com/ionathas78/torch-and-quill-display.git
git -C torch-and-quill-display checkout --detach 8f10f8ad4571dac3fb83f9e06e5d48f1e1eace16
cd my-dungeon
```

### 2. Generate and validate the manifest

Save the following as `build-dungeon.mjs` in the destination repository root. This small worked example reuses the template’s gate and passage images. Edit it to match the requested adventure. Use a new title and adventure ID for a new dungeon, and keep IDs stable when revising that same dungeon.

```js
import { writeFile } from "node:fs/promises";
import {
  dungeon, floor, room, corridor, marker, toDungeonJSON
} from "../torch-and-quill-display/tools/dungeon-builder.mjs";

const gate = room("Gatehouse", [0, 0, 3, 2], {
  description: "A bronze gate stands open on a stone courtyard.",
  image: "./images/gate.svg",
  imageAlt: "An open bronze gate"
});
const passage = corridor("East Passage", [3, 0, 2, 2], {
  description: "A stone passage leads east from the gatehouse.",
  image: "./images/passage.svg",
  imageAlt: "A stone passage"
});

const draft = dungeon("Bronze Gate Watch", { id: "bronze-gate-watch" });
draft.floors.push(floor("Ground Floor", [5, 2], {
  ingress: gate,
  tiles: [gate, passage]
}));
draft.entities.push(marker("party", "The Company", gate));

// Validate before replacing the starter manifest.
const json = toDungeonJSON(draft);
await writeFile(new URL("./adventure.json", import.meta.url), json);
```

Run `node build-dungeon.mjs`. If validation fails, correct the source and run it again. The export checks the manifest structure, tile geometry, and references. Check that every local artwork file exists at the exact case-sensitive path given in the manifest.

- **Layout.** Bounds use `[left, top, width, height]`. Tiles on the same floor connect when they share an edge. Give tile IDs adventure-wide uniqueness, each floor an explicit ingress, and each tile a description. Use `stairwell()` with `link(fromTile, destination)` for stairs between floors or `link()` for connections across gaps.
- **Artwork.** Set `image` and `imageAlt` for each room. Image paths are relative to `adventure.json`. Set `corridorImage` for shared hallway art. Add `image` and `imageAlt` to each token you want illustrated. An empty token image leaves the portrait hidden.
- **GM content.** Use `marker()` for starting tokens and type `room` for fixed keyed locations. Add `gmNotes` to tiles or tokens for prepared encounters, treasure, and other GM material. Use `trap()` for a trap marker with an optional `trigger` and `trapState`.
- **Secrets and wandering encounters.** Add `secretRoute(name, [entry, exit])` to `draft.secrets` for a hidden door. Add initially unexplored corridor tiles between the endpoints for a hidden passage. Use `wandering(chance, [encounter(name, options)])` as the floor’s `wanderingMonsters` option. See the [complete constructor example and manifest reference](https://github.com/ionathas78/torch-and-quill-display/blob/8f10f8ad4571dac3fb83f9e06e5d48f1e1eace16/README.md#build-an-adventure-from-code).

### 3. Commit, publish, and verify

1. Update `index.html` with the new title, introduction, and cover image and alt text. Keep the **Open GM display** link and its script. The script builds the launcher URL from the location of the published `adventure.json`.
2. Run `git remote -v` and check that `origin` points at the destination repository. Review the generated JSON and image files, then stage and publish from that checkout. Use an authorized branch and open a pull request if the destination requires one. The generator and sibling display checkout are authoring tools. The deployed site needs the manifest, landing page, and referenced assets.

   ```sh
   git add adventure.json index.html images/
   git diff --cached --check
   git commit -m "Publish the dungeon adventure"
   git push -u origin HEAD
   ```

3. In the destination repository’s **Settings → Pages**, choose **Deploy from a branch**, select the branch with the published files and **/(root)**, then save. If Pages is already configured, check that the commit reached its publishing branch. Wait for a successful deployment and copy the published site URL from Pages. [GitHub Pages publishing guide](https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site)
4. Open `adventure.json` under that site URL and confirm it returns the new manifest with the expected title and ID. Open the landing page, select **Open GM display**, and confirm the loaded dungeon title, ingress and first reveal, room artwork, and one stair link if the dungeon has multiple floors. Report the destination commit, published manifest URL, and any step you could not verify.

The display saves each session in your browser by manifest URL and adventure ID. Adventure descriptions, artwork, and authored GM notes are publicly served with the site. Use session notes for details you want to keep out of the public manifest.

The map, text, and illustrations in this example are original to the template, based on the ancient myth of Theseus, Ariadne, and the Minotaur.
