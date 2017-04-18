Meme-Bot will load the configuration from `./config.json`. 

## JSON Configuration Properties

| Property           | Type            | Value                                                                                    |
|--------------------|-----------------|------------------------------------------------------------------------------------------|
| `token`            | `str`           | Discord user API token. E.g `9u0QWNcwqjpwq...` *(No, this is not really a token)*                                          |
| `meme_directories` | `list` of `str` | Directories to search for memes in. E.g `/~/memes`                                       |
| `file_types`       | `list` of `str` | File extensions to consider while searching for memes. Should not include dot. E.g `jpg` |

## JSON Default Configuration Values

| Property           | Type            | Default Value                                                                                                                                                                        |
|--------------------|-----------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `token`            | `str`           | <api token, read from stdin>                                                                                                                                                  |
| `meme_directories` | `list` of `str` | `["<installation directory>/Memes", "<installation directory>/memes", "<user home>/Pictures/Memes>", "<user home>/pictures/memes, "<user home>/memes", "<user home>/Memes")]` |
| `file_types`       | `list` of `str` | `["jpg", "jpeg", "png", "gif", "tiff", "bmp"]`  