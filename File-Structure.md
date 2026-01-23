# This is orignal documentaiton

## collection.db
collection.db contains the user's beatmap collection data. This file can be transferred from one osu! installation to another. However, this will not work if the PC does not have all of the collected beatmaps installed.

### collection.db format


* Int | Version (e.g. 20150203)
* Int | Number of collections


Data Type | Description


* String    | Name of Collection
* Int       | Number of beatmaps in collection
* String*   | Beatmap MD5 hash. Repeated for as many beatmaps as are in the collection.

# My documentations

I've never really worked with binary so it was pretty trial and error until everything made sense, (had to make an ddelte a lot of osu collections) I Think if I new how binary worked in operating systems it would be a lot easier

### Colleciton version
-> `int32bit` (8 hexadecimal values long)

### Number of collecitons you have in total
-> `int32bit` (8 hexadecimal values long)

### indication of start of new collection
-> `0b`

### How long the name of your collection is
-> Single integer value up to `19` (2 hexadecimal values long)

*probably capped at 19 because `0b 20` indicates a new beatmap*

### indication of start of new collection
-> `0b`

### name of beatmap
-> `HEXA ASCII`

### Number of maps you have in an collection
-> `int32bit` (8 hexadecimal values long)

### The actual beatmap
-> `MD5 string hash`

*If it doesn't end with `0b 20` then that means its the end of the legacy osu! collection.db file*

### indication of start of new collection
-> `0b 20`



<img width="1375" height="873" alt="image" src="https://github.com/user-attachments/assets/893ae928-4070-425c-8f9e-37bd7cc84b08" />

