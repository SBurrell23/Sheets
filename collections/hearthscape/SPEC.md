# Spec — Hearthscape

Original music, in two kinds. The credit line says which is which.

- **"Theme of ..."** -- the theme of each of the seven lands in the browser game Hearthscape,
  16 bars each.
- **"... inspired by the game Hearthscape"** -- new tunes in the same spirit, 32 bars each,
  that are not in the game.

## The seven themes

The game itself is the source: `src/client/songs.js` in the `hearthscape`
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

## The inspired tunes

Each starts from one scene and gets its own key, metre and rhythm. What has worked:

- **The melody carries the mood by itself.** These are played as a tune over plain chords, so
  colour that lives only in maj7s and slash chords is lost.
- **A hook in the first bar.** Even stepwise motion with no rhythmic idea came out dull.
- **32 bars earn their length:** 16 to set up the tune, 8 somewhere new, 8 bringing the opening
  back with a different ending.
