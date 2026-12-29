# Spec — Hearthscape

The theme of each of the seven lands in the browser game Hearthscape. This is original
music, and the game itself is the source: `src/client/songs.js` in the `hearthscape`
repository holds every note.

**Nothing is simplified.** The melody is the game's lead part, note for note, rests
included, in its own key, metre and tempo. The chord symbols name exactly the notes the
game holds under each bar, which is why this is the one set with `dim7`.

- One step in the game is an eighth note, `2` here.
- The game's `bpm` counts quarters. In 6/8 the tempo here counts dotted quarters, so it is
  two thirds of that, rounded.
- 7/8 is counted 3+2+2, the way the game's bass plays it. Its tempo is in quarters.
- The game spells everything with sharps. Coins in the Bazaar and The Road to Kingsreach
  are respelled with flats to suit their keys.
- Harp fills, countermelodies, bass and drums are left out.
- The tunes loop in the game. The closing barline and fermata are this site's; two of the
  tunes end over a dominant chord because it leads back to the start.
