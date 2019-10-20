Welcome to the unc_codingbootcamp_project1 wiki!

**API Related Functions and Data Structures:**

**callItunesApi(search)**:  Takes in search criteria and calls the iTunes API, and extracts the needed datasets to create a results object.

itunesObj = {
      artistName: Name of Artist 
      trackName: A track name from the artist
      artistId: Itunes id - may need for future calls
      albumName: Name of album the track song was from
      releaseDate: Date the album was released
      previewUrl: Url to play 30 sec preview of the trackName
      artworkUrl30: url to album cover - size 30
      artworkUrl60: url to album cover - size 60
      artworkUrl100: url to album cover - size 100
    };

This function then calls updateFireBaseItunesData, which writes the above itunesObj object to FireBase.