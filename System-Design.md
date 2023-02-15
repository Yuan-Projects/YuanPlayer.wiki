## yuanplayer-core diagram


![](https://lucid.app/publicSegments/view/9c0d4da4-8f77-4bca-86b7-ab29560d6a64/image.png)

## Player

**Features**

- `nativeControls` - A developer can choose which type of controls to use for the player. Defaults to our custom UI, but allows to switch to the built-in controls provided by the browsers.

## The Playlist

**Features**

- The shuffle playback can be turned on/off.
  - When the repeat mode is 'one', this option has no effect.
  - When it is on
    - Generate a new playlist based on the original one.
    - Point the `index` to `0`.
    - When the next track is to be played, choose the next track in the new playlist.
    - When the previous track is to be played, choose the previous one in the new playlist.
  - When it is off
    - remove the newly generated playlist(if any), and use the original playlist.
    - Point the `index` to `0`.
    - When the next track is to be played, choose the next track in the original playlist.
    - When the previous track is to be played, choose the previous one in the original playlist.
- Repeat mode: `['all', 'one', 'off']`
  - When it is 'all', play the track in the playlist in order and repeat the playlist infinitely.
  - When it is 'one', repeat the current track when the playback finishes.
  - When it is 'off', the playback stops at the end of the playlist.
- When remove an item from the list
  - The original list and the newly created list (if any) should remove this item from them.
  - If this item is the current one (is playing or to be played)
    - Stop the playback first
    - If no one item left in the lists, reset the player object
    - If there are items left, try to move onto the next one in the list, if it's the last one, use the previous one.
  - If this item is not the current one
    - if the index of the item to be removed is less than current index, decrease current index by `1`
    - otherwise, do nothing


