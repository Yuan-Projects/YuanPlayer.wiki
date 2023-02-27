## Part 1. Constructor Options

**`controls` Option**

* When its value is `false`, the player should not be displayed on the page.
* When its value is `true` or `"system"`, the default player UI provided by the browser should be used.
* When its value is `default`, which is the default value for this option, the default YuanPlayer UI should be used.

## Part 2. UI

Case 1. Play/Pause icon

* The pause icon will replace the play icon when the play action is triggered.
* The play button should display when the audio is paused
* The pause button should display when the audio is playing


Case x. Set playlist after initialization

1. Initialize the player with an empty playlist
2. Call the `setPlaylist()` method
3. Make sure the playlist is rendered correctly.
4. Make sure the lyric of current track is displayed correctly (if any).
5. Click the play button, the first track in the list should be played.

Case X. Remove one item from the playlist
1. There are some items in the playlist
2. Remove them one by one until the playlist is empty
3. Observe the playlist, it should be empty or there is a tip about the list.
4. The lyric panel (if any) should also be empty.