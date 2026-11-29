# Torch & Quill Adventure Template

**Ariadne’s Thread** is a system-neutral adventure beneath Knossos. A red cord is tied to the gate. Two ways around the upper galleries meet at the stair, and the Minotaur waits in the deep labyrinth.

## Play Ariadne’s Thread

Open this repository’s GitHub Pages site and select **Open GM display**. The launch page passes the hosted adventure manifest to the shared display. Tap a shadow to reveal it and tap it again to read the description. The **Show players** control is available for screen sharing.

Start at the Bronze Gate. Ariadne asks the party to find a missing prisoner and return before the gate is shut at dusk. The prisoner is hiding on the dry ledge of the cistern and fears crossing the chamber above without an escort. The Minotaur can be bargained with. It wants the door opened and a way out of Knossos. Give the players a moment to decide how much of that promise they can keep.

Drop pins at the turns as the party carries the spool. On the way back, let the party follow the thread or take the other branch if circumstances change. The pin at the gate is a fixed landmark.

## Make an adventure

1. Use **Use this template** on GitHub and give the new repo a name.
2. Edit `adventure.json`. Set a new adventure ID and title. Define each floor’s size, ingress, and tiles. Tile coordinates use `[left, top, width, height]`. Tiles sharing an edge connect automatically. Use `links` for stairs and other connections that cross a gap.
3. Write a description for every tile. Store images in `images/` and reference them relative to the manifest. Give each room its own illustration and alt text. Set `corridorImage` for shared corridor art or add an image to a particular tile.
4. Set starting entities in `entities` with their starting tile IDs. Set `fixed: true` for landmarks that stay put. Update the title, introduction, and cover art in `index.html`.
5. In **Settings → Pages**, publish from your default branch and the repository root. Open the published landing page and launch the display. Check the first reveal, one cross-floor link, and a room illustration.

The display saves each session in your browser by manifest URL and adventure ID. Adventure descriptions and artwork are publicly served with the site. Keep GM-only material in your own notes if your players will have the site URL.

The map, text, and illustrations in this example are original to the template, based on the ancient myth of Theseus, Ariadne, and the Minotaur.
