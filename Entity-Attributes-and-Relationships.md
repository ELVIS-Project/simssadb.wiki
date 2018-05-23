# Entity Attributes and Relationships

The following are ideas for the attributes and relationships of each entity. Not all of these fields are mandatory, but we could decide on which ones are and probably enforce them on the database.

## Musical Work

### Attributes

* Title
* Alternative title
* Subtitle
* Opus
* Religiosity (Should it just be religious/secular or should we specify a religion?)
* Bibliographic identifiers
* Range date composed (maybe this should go in the ``COMPOSED`` relationship between person and musical work)
* Range date published (maybe this should go in the ``PUBLISHED`` relationship between person and musical work)
* URI
* Date added (internal, will be generated automatically)
* Added by

### Relationships

* Musical Work ``IS_OF`` Genre (Should we allow a work to be of multiple genres?)
* Person ``COMPOSED`` Musical Work (Many-to-many, i.e., a work can be attributed to many composers)
* Musical Work ``COMPOSED_AT`` Geographic Area
* Musical Instance ``INSTANTIATES`` Musical Work
* Section ``PART_OF`` Musical Work
* Part ``PART_OF`` Musical Work

## Genre

### Attributes

* Name
* URI
* Date added (internal, will be generated automatically)
* Added by

### Relationships

* Musical Work ``IS_OF`` Genre (Should we allow a work to be of multiple genres?)

## Geographic Area

### Attributes

* Name
* URI
* Date added (internal, will be generated automatically)
* Added by

### Relationships

As in the [DIAMM model](https://ddmal.teamwork.com/#files/4091426?v=1), we define a recursive relationship in which a geographic area can contain another geographic area an so on

* Geographic Area ``PART_OF`` Geographic Area
* Musical Work ``COMPOSED_AT`` Geographic Area
* Person ``BORN_IN`` Geographic Area
* Institution ``LOCATED_IN`` Geographic Area

## Alternative Encoding for Geographical Area

This way would be easier to query but might cause problems for corner cases (i.e. country does not exist anymore, we don't know the city where the composer was born, just the country, etc)
Also people might disagree as to what constitutes a region (but that would also be a problem with the other approach I think)

### Attributes

* City
* Region
* Country

### Relationships

* Musical Work ``COMPOSED_AT`` Geographic Area
* Person ``BORN_IN`` Geographic Area
* Institution ``LOCATED_IN`` Geographic Area

## Section

### Attributes

* Title
* Ordering inside of musical work (i.e 1st movement, 2nd movement, etc)
* URI
* Date added (internal, will be generated automatically)
* Added by

### Relationships

* Section ``PART_OF`` Musical Work
* Part ``PART_OF`` Section
* Musical Instance ``INSTANTIATES`` Section
* Person ``COMPOSED`` Section

## Part

### Attributes

* Title
* URI
* Date added (internal, will be generated automatically)
* Added by

### Relationships

* Part ``PART_OF`` Musical Section
* Part ``PART_OF`` Section
* Musical Instance ``INSTANTIATES`` Part
* Part ``WRITTEN_FOR`` Instrument/Voice
* Person ``COMPOSED`` Part

## Instrument/Voice

### Attributes

* Name
* URI
* Hornbostel–Sachs Number (I know this is not universal but I thought it might be interesting to have?)
* Date added (internal, will be generated automatically)
* Added by

### Relationships

* Part ``WRITTEN_FOR`` Instrument/Voice
* Symbolic Music ``CONTAINS`` Instrument/Voice (not too sure about the name of this relationship)

## Musical Instance

### Attributes

* Title
* URI
* Date added (internal, will be generated automatically)
* Added by

### Relationships

* Musical Instance ``INSTANTIATES`` Musical Work
* Musical Instance ``INSTANTIATES`` Section
* Musical Instance ``INSTANTIATES`` Part
* Source ``SOURCE_OF`` Musical Instance
* Symbolic Music ``MANIFESTS`` Musical Instance
* Image ``MANIFESTS`` Musical Instance
* Audio File ``MANIFESTS`` Musical Instance

## Symbolic Music File

### Attributes

* File type
* File size
* Date added (internal, will be generated automatically)
* Added by
* Version (i.e. XML version 1.0, MEI version 3.0)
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
* URI
* Date added (internal, will be generated automatically)
* Added by

### Relationships

* Symbolic Music File ``MANIFESTS`` Musical Instance
* Symbolic Music File ``ENCODED_WITH`` Encoder
* Extracted Feature ``FEATURE_OF`` Symbolic Music File
* Research Corpus ``CONTAINS`` Symbolic Music File
* Symbolic Music File ``NOTATED_IN`` Notation Type
* Validator ``VALIDATES`` Symbolic Music File

## Audio File

### Attributes

* File type
* File size
* Length
* Date added (internal, will be generated automatically)
* Added by
* Version (i.e. FLAC version 1.3.2)
* Recording date
* Encoding date
* URI
* Date added (internal, will be generated automatically)
* Added by

### Relationships

* Audio File ``MANIFESTS`` Musical Instance
* Audio File ``ENCODED_WITH`` Encoder
* Extracted Feature ``FEATURE_OF`` Audio File
* Research Corpus ``CONTAINS`` Audio File
* Validator ``VALIDATES`` Audio File

## Image File

### Attributes

* File type
* File size
* Date added (internal, will be generated automatically)
* Added by
* Color mode
* Date created
* Compression type
* Color mode
* Gama correction
* Color calibration
* Pixel array (Pixel width vs height)
* Spatial resolution (in ppi, pixels per inch)
* Encoding date
* URI
* Date added (internal, will be generated automatically)
* Added by

### Relationships

* Image File ``ENCODED_WITH`` Encoder
* Image File ``IMAGE_OF`` Page
* Image File ``MANIFESTS`` Musical Instance

## Research Corpus

### Attributes

* Name
* URI
* Date added (internal, will be generated automatically)
* Added by

### Relationships

* Research Corpus ``USED_IN`` Experimental Study
* Research Corpus ``CONTAINS`` Symbolic Music File
* Research Corpus ``CONTAINS`` Audio File
* Research Corpus ``CONTAINS`` Image File
* Research Corpus ``CONTAINS`` Extracted Feature
* Person ``CREATED`` Research Corpus

## Experimental Study

### Attributes

* Title
* Date performed
* Published (Y/N)
* Date published
* Link to study
* URI
* Date added (internal, will be generated automatically)
* Added by

### Relationships

* Person ``CREATED`` Experimental Study
* Person ``CONTRIBUTED_TO`` Experimental Study
* Experimental Study ``USES`` Research Corpus
* Experimental Study ``ASSOCIATED_WITH`` Institution

## Extracted Feature

### Attributes

* Name
* Value (encoded as an array)
* URI
* Date added (internal, will be generated automatically)
* Added by

### Relationships

* Extracted Feature ``FEATURE_OF`` Symbolic Music File
* Extracted Feature ``FEATURE_OF`` Audio File
* Research Corpus ``CONTAINS`` Extracted Feature
* Extracted Feature ``EXTRACTED_WITH`` Software (make sure that this is on the table and part of the primary key)

## Source

### Attributes

* Title
* Date of publication
* Editorial notes
* Physical/Electronic
* Language (can sources be in more than one language?)
* URI
* Date added (internal, will be generated automatically)
* Added by

### Relationships

* Source ``ENCODED_BY`` Encoder
* Page ``BELONGS_TO`` Source
* Source ``PART_OF`` Collection Of Sources
* Source ``PART_OF`` Archive
* Source ``SOURCE_OF`` Musical Instance
* Validator ``VALIDATES`` Source
* Person ``PUBLISHED`` Source (Do we distinguish between authored/edited/published a source? Can institutions publish sources)

## Notation Type

### Attributes

* Name
* URI
* Date added (internal, will be generated automatically)
* Added by

### Relationships

* Symbolic Music File ``NOTATED_IN`` Notation Type

## Person

### Attributes

* Name
* Range date of birth
* Range date of death
* URI
* Date added (internal, will be generated automatically)
* Added by

### Relationships

* Person ``COMPOSED`` Musical Work
* Person ``CREATED`` Research Corpus
* Person ``CREATED`` Experimental Study
* Person ``CONTRIBUTED_TO`` Experimental Study
* Person ``PUBLISHED`` Source
* Person ``ASSOCIATED_WITH`` Institution
* Validator ``IS`` Person
* Encoder ``IS`` Person
* User ``IS`` Person

## Institution

* Name
* URI
* Date added (internal, will be generated automatically)
* Added by

### Relationships

* Person ``ASSOCIATED_WITH`` Institution
* Institution ``LOCATED_AT`` Geographic Area
* Archive ``PART_OF`` Institution

## Page

### Attributes

* Page number
* URI
* Date added (internal, will be generated automatically)
* Added by

### Relationships

* Page ``ENCODED_WITH`` Software
* Page ``PART_OF`` Source
* Image File ``IMAGE_OF`` Page

## Archive

### Attributes

* Title
* URI
* Date added (internal, will be generated automatically)
* Added by

### Relationships

* Archive ``PART_OF`` Instititution
* Source  ``PART_OF`` Archive
* Collection of Sources ``PART_OF`` Archive

## Collection of Sources

### Attributes

* Title
* Date of publication
* URI
* Date added (internal, will be generated automatically)
* Added by

### Relationships

* Collection of Sources ``PART_OF`` Archive
* Source ``PART_OF`` Archive

## Validator

### Attributes

* Name
* URI
* Date added (internal, will be generated automatically)
* Added by
* Configuration File
* Workflow

### Relationships

* Validator ``VALIDATES`` Source
* Validator ``VALIDATES`` Symbolic Music File
* Validator ``VALIDATEES`` Image File
* Validator ``VALIDATES`` Audio File
* Validator ``IS`` Person
* Validator ``IS`` Software

## Encoder

### Attributes

* Name
* URI
* Workflow (can it just be a string describing how it was done or should we have a more strict way of representing this?)
* Date added (internal, will be generated automatically)
* Configuration File
* Added by

### Relationships

* Symbolic Music File ``ENCODED_WITH`` Encoder
* Audio File ``ENCODED_WITH`` Encoder
* Image File ``ENCODED_WITH`` Encoder
* Source ``ENCODED_BY`` Encoder
* Encoder ``IS`` Person
* Encoder ``IS`` Software

## Software

### Attributes

* Name
* Version
* URI
* Date added (internal, will be generated automatically)
* Added by

### Relationships

* Validator ``IS`` Software
* Encoder ``IS`` Software
* Extracted Feature ``EXTRACTED_WITH`` Software

## User

### Attributes

* Name
* Username
* Date joined

### Relationships


* User ``IS`` Person
* Any attribute that is called "Added by" should reference a user (this will happen automatically)
* User ``ASSOCIATED_WITH`` Institution

References:

[Technical Guidelines for Digitizing Archival Materials for Electronic Access: Creation of Production Master Files](https://www.archives.gov/files/preservation/technical/guidelines.pdf)