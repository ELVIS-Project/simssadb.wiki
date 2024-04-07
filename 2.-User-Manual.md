Welcome to SimssaDB! This page will explain how to use SimssaDB from a user's perspective without delving in to the backend. 

## Search

You may search or browse for the piece that you want via content or metadata. Enter a word in the search bar to query all musical works for matches in the work's name or composer.

<p align="center">
<img width="800" alt="Screenshot of the Search Page" src="https://github.com/ELVIS-Project/simssadb/assets/77650832/bd3a916d-7228-489c-9355-20e790e0ddf1"> <img width="800" alt="Screenshot of the Search Page with search results for word 'maggio'" src="https://github.com/ELVIS-Project/simssadb/assets/77650832/51aabe1d-0c97-4f38-8a38-dfe7a9798eee">
</p>


### Filters:
You may filter your search results by the options on the left hand side when applicable. Genre (Type of work) refers to the type of musical work, like Song, Mass, and Motet, while Genre (Style) can refer to styles such as Renaissance.

### Features:
A feature is quantitative information that measures a characteristic of a segment of music in a simple, consistent and precisely-defined way. As features are represented numerically, you can filter for ranges of features. For example, filter for musical works less than a minute long; with at least two independent voices; with at least 20 pitches; and so on.
The measurements of features vary. Duration is measured in seconds. Amount of a feature is measured against the total amount in the piece; i.e., amount of staccato represents the number of notes with a duration less than 0.1 seconds, divided by the total number of notes in the piece. Prevalence is also a fraction; i.e., prevalence of the most common pitch refers to the fraction of notes that correspond to the most common pitch.
<p align="center"> <img width="800" alt="Screenshot of search result for query 'maggio', with filters applied." src="https://github.com/ELVIS-Project/simssadb/assets/77650832/b6739cfa-c6cb-4b4d-bf06-9637cd00caf8"> </p>
For more explanation on features, visit [jSymbolic's manual](https://jmir.sourceforge.net/manuals/jSymbolic_manual/home.html), which explains the features that may be extracted by the software.

## Download
Once you locate the file(s) you would like to download, you may add the file to your cart by clicking the downwards-pointing arrow to reveal the green '+' button directly from the search page as seen in the below image. You may also click the file to view more information and use the same green '+' button from that page.
<p align="center"><img width="800" alt="Screenshot of search result for 'maggio' with related files that may be added to cart shown." src="https://github.com/ELVIS-Project/simssadb/assets/77650832/72df21ab-47d2-464a-8773-ba77e284d336"></p>

Download the files that you have added to your cart by clicking the Download Cart tab, where you may review your downloads and select the Download Your Cart! button.

## Input   
You may add files or metadata about a musical work into the database using the Upload page. To upload a file, one must input the relevant information. 

SimssaDB emphasizes the importance of tracking provenance and of validating information. Please ensure that you are not adding information into the database that already exists. For each section of metadata, there is a checkbox with which you can indicate if this is new metadata that does not exist in the database, or if it does exist in the database, and you are selecting a pre-existing piece of information. Please attempt at selecting from the database before inputting your own information. For example, if you want to add an XML file to the piece Missa Inviolata by Pierre (de) La Rue, you can type the title of the musical work into the respective autofill input element to see if it exists, and select it if it does to avoid duplicates.

<p align=center>
<img width="800" alt="Upload page's autofill element for musical work titles" src="https://github.com/ELVIS-Project/simssadb/assets/77650832/dcd0d04b-e1aa-411d-8db4-bdea61f3601c">
</p>
The first page of the upload form is for the metadata about the musical work. When you click the submit button at the bottom of the page, it will bring you to a second upload form for the metadata about the file you are uploading, as well as for the file itself to be inserted. If you only plan to add metadata about a work, you may leave the second form blank and simply press submit.


# Query Formatting

If you are searching for something in the simssa database, consider the following cases to adjust your query to make sure you are getting all the results available.

1. Apostrophes
- Consider _À l'heure - Josquin des Prez_. This piece is saved as _A lheure_ in the database. À and A are distinct, and so are _heure/l'heure_ and _lheure_. This means that searching for 'À lheure' or 'A l'heure' or 'heure' will not work. Querying for _lheure_ will work. Consider removing the apostrophes from your queries if they do not return the files you are searching for.
- Similar cases: _Faulte d'argent_ - Josquin des Prez requires searching for _dargent_ since that is how it appears in the database. _Missa Qual e il piu grande'amore_, however, is spelled this same way in the database, so _grande'amore_ and _grande amore_ work.

2. Spelling
- Spelling from the 14th and 15th centuries differs from spelling today - like Antoine Busnoys' _Au gre de mes ieulx_. Consider searching for the composer rather than the name of their work if you are unsure of the spelling found in the database.
- Another case is Johannes Martini's _Il est tousjours_, which cannot be found by searching for _toujours_ nor _tous_.
- _Est_ and _es_ are not the same. Spelling from certain sources may not exactly match what is in the simssa database. Consider alternate spelling, or consider removing words with multiple spellings from your query.

3. Spacing
- Ensure your queries are spaced correctly. _Estil merchy_ cannot be found by querying _Est il merchy_.