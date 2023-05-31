Welcome to SimssaDB! This page will explain how to use SimssaDB from a user's perspective without delving in to the backend. 

## Search

You may search or browse for the piece that you want via content or metadata. Enter a word to query for in the search bar and apply filters as desired before clicking filter. To search by content extracted by jSymbolic, filter by features  by clicking any label on the right hand side, such as Chords and Vertical Interval Features, which will show a drop-down screen that allows for specifying feature-range searches via a slider.

![Search page screenshot](https://github.com/rebmizrahi/simssadb/assets/77650832/646cfdf6-1b65-4320-867b-39001d1af88d)

### Filters:
You may filter your search results by the options on the left hand side when applicable. Genre (Type of work) refers to the type of musical work, like Song, Mass, and Motet, while Genre (Style) can refer to styles such as Renaissance.

### Features:
A feature is quantitative information that measures a characteristic of a segment of music in a simple, consistent and precisely-defined way. As features are represented numerically, you can filter for ranges of features. For example, filter for musical works less than a minute long; with at least two independent voices; with at least 20 pitches; and so on.
The measurements of features vary. Duration is measured in seconds. Amount of a feature is measured against the total amount in the piece; i.e., amount of staccato represents the number of notes with a duration less than 0.1 seconds, divided by the total number of notes in the piece. Prevalence is also a fraction; i.e., prevalence of the most common pitch refers to the fraction of notes that correspond to the most common pitch.
For more explanation on features, visit [jSymbolic's manual](https://jmir.sourceforge.net/manuals/jSymbolic_manual/home.html), which explains the features that may be extracted by the software.

## Download
Once you locate the file(s) you would like to download, you may add the file to your cart by clicking the downwards-pointing arrow to reveal the green '+' button directly from the search page as seen in the below image. You may also click the file to view more information and use the same green '+' button from that page.

![237157660-c58da333-714e-4243-baba-7850a10b3c0c](https://github.com/rebmizrahi/simssadb/assets/77650832/79db196d-99ac-4284-95c2-c61ed053af3f)

Download the files that you have added to your cart by clicking the Download Cart tab, where you may review your downloads and select the Download Your Cart! button.

## Input   
To upload a file, one must input the relevant information. SimssaDB emphasizes the importance of tracking provenance and of validating information.

An account is required to upload files. The original uploader's account is the only one who can edit and delete their uploaded files.

The upload page can be reached from the main page. It is currently under construction.

# Query Formatting

If you are searching for something in the simssa database, consider the following cases to adjust your query to make sure you are getting all the results available.

1. Apostrophes
- Consider _À l'heure - Josquin des Prez_. This piece is saved as _A lheure_ in the database. À and A are distinct, and so are _heure/l'heure_ and _lheure_. This means that searching for 'À lheure' or 'A l'heure' or 'heure' will not work. Querying for _lheure_ will work. Consider removing the apostrophes from your queries if they do not return the files you are searching for.
- Similar cases: _Faulte d'argent_ - Josquin des Prez requires searching for _dargent_ since that is how it appears in the database. _Missa Qual e il piu grande'amore_, however, is spelled this same way in the database, so _grande'amore_ and _grande amore_ work.

2. Spelling
- Spelling from the 14th and 15th centuries differs from spelling today. Consider Antoine Busnoys' _Au gre de mes ieulx_. Consider searching for the composer rather than the name of their work if you are unsure of the spelling found in the database.
- Consider also Johannes Martini's _Il est tousjours_, which cannot be found by searching for _toujours_ nor _tous_.
- _Est_ and _es_ are not the same. Spelling from certain sources may not exactly match what is in the simssa database. Consider alternate spelling, or consider removing words with multiple spellings from your query.

3. Spacing
- Ensure your queries are spaced correctly. _Estil merchy_ cannot be found by querying _Est il merchy_.