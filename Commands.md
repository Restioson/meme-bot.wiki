This page documents available commands

## Meme

**Usage:** `~meme <meme-keywords>`

This command will search for file with the extensions specified in the config (by default `.jpg`, `.jpeg`, `.png`, `.gif`, and `.tiff` in the directories specified in the config (by default `./Memes`, `./memes`, `~/Pictures/Memes`, `~/pictures/memes`, `~/memes`, and `~/Memes`). It will then select the meme which has the highest score, calculated like this: `score = keyword_matches`, where `keyword_matches` is equal to the sum of the number of times a given keyword is in the filename

**Score calculation code (as of v1.3.1)**
```python
# Calculate meme similarity score
def meme_matches(query, meme_file_name):

    # Tokens
    tokens_query = query.split(" ")
    tokens_meme = "".join(meme_file_name.split(".")[:-1]).split(" ")

    # How many same tokens
    same = 0.0

    # Loop
    for token_query in tokens_query:

        for token_meme in tokens_meme:

            if token_query.lower() == token_meme.lower():

                same += 1.0

    # Return similarity score
    return same
```

Run this to send a meme.

## Reload

**Usage:** `~reload`

Reloads the config (*except* for the api token) and rediscovers image files in specified directories. Run this if you have downloaded a new meme and wish to make it "visible" to the selfbot.

## Add meme folder
**Usage:** `~addmemefolder <meme_folder_path>`

Adds `meme_folder_path` to paths to discover memes in. Run this to add meme folders to the bot.