# Entity Attributes

The following are ideas for the attributes of each entity. There are no relationships specified, i.e. a musical work containing
a section. Those relationships are already defined in the Entity Relationship Model. Not all of these fields are mandatory, but we could decide on
which ones are and probably enforce them on the database.
Internal database attributes (such as unique IDs) are not shown

## Musical Work

* Title
* Alternative title
* Subtitle
* Opus
* Religiosity (Should it just be religious/secular or should we specify a religion?)
* Bibliographic identifiers

## Genre

* Name
* URI

## Composer

* Name
* Date of birth
* Date of death
* List of alternative spellings (not sure if this is necessary if we have an URI)
* URI

## Geographic Area

(as in the DIAMM model, we could define a recursive relationship here in which a geographic area can contain another geographic area an so on)
* Name
* URI

## Section

* Title
* Ordering inside of musical work (i.e 1st movement, 2nd movement, etc)

## Part

* Title

## Instrument/Voice

* Name
* URI
* Hornbostel–Sachs Number (I know this is not universal but I thought it might be interesting to have?)

## Musical Instance

This is abstract, I'm not too sure which attributes to add. I understood it to be a connector between musical work, image or symbolic file and source

* Title

## Symbolic Music

* File type
* File size
* Date added
* Added by
* Version (i.e. XML version 1.0, MEI version 3.0)
* Link to the file (URI?)
* Encoding date
* Accidentals encoded (Y/N)
* Real octave used (Y/N)
* Tuning systems specified (Y/N)
* Written for transposing instrument (Y/N)
* Instrument specified (Y/N)
* Tempo specified (Y/N)
* Precise rhythmic information specified (Y/N)
* Mensural notation (Y/N)
* Steady tempo (Y/N)
* Dynamic markings present (Y/N)
* Performance markings present (Y/N)

## Audio File

* File type
* File size
* Length
* Date added
* Added by
* Version (i.e. XML version 1.0, MEI version 3.0)
* Link to the file (URI?)
* Encoding date

## Audio Encoder

* Software name
* Software version
* Configuration file (not too sure about this)

## Image

* File type
* File size
* Date added
* Added by
* Color mode
* Date created
* Compression type
* Color mode
* Gama correction
* Color calibration
* Pixel array (Pixel width vs height)
* Spatial resolution (in ppi, pixels per inch)
* Link to the file (URI?)
* Encoding date

## Image Encoder

Maybe some of the metadata above can go in here?

* Software name
* Software version
* Configuration file (not too sure about this)

## Research Corpus

* Name
* Curator (or should I name it author?)
* Date created

## Experimental Study

* Title
* Author
  * (Maybe we should create a entity for authors? It could contain some basic info like name, title, institution, email, and many entities could reference it)
* Contributors (list)
* Institution
* Date performed
* Published (Y/N)
* Date published
* Link to study

## Extracted Feature

* Name
* Value (encoded as an array)
* Extractor software (maybe this could also be an entity and would similar attributes to both encoder entities)

## Symbolic Encoder

* Software
* Version
* Configuration file (not too sure about this)

## Source

* Title
* Publisher
* Date of publication
* Number of pages
* Physical/Electronic

## Notation Type

* Name
* URI

## Author

* Name
* Date of birth
* Date of death
* URI

## Institution

* Name
* URI

## Page

* Page number

## Archive

* Title
* URI

## Collection of Sources

* Title
* Date of publication

## Validator

* Software
* Version
* Configuration file (not too sure about this)

References:

[Technical Guidelines for Digitizing Archival Materials for Electronic Access: Creation of Production Master Files](https://www.archives.gov/files/preservation/technical/guidelines.pdf)