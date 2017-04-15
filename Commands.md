#Commands
This page documents available commands

## Meme

**Usage: **`~meme <meme-keywords>`

This command will search for file with the extensions specified in the config (by default `.jpg`, `.jpeg`, `.png`, `.gif`, and `.tiff` in the directories specified in the config (by default `./Memes`, `./memes`, `~/Pictures/Memes`, `~/pictures/memes`, `~/memes`, and `~/Memes`. It will then select the meme which has the highest score, calculated like this: `score = keyword_matches / tokens_in_filename`, where `keyword_matches` is equal to the sum of the number of times a given keyword is in the filename, and `tokens_in_meme_filename` is equal to the amount of *tokens* (strings separated by the space character) in the filename.

**Score calculation code (as of v1.0)**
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

            if token_query == token_meme:

                same += 1.0

    # Return similarity score
    return same / float(len(tokens_meme))
```

## Reload

**Usage:** `~reload`

Reloads the config (*except* for the api token) and rediscovers image files in specified directories. Run this if you have downloaded a new meme and wish to make it "visible" to the selfbot.