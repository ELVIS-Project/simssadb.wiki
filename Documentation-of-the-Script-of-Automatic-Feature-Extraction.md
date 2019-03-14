## Overview

The functions for automatic feature extraction are located within the script of `feature_extraction`, under the folder of `feature_extraction`, which can extract features for either a single symbolic file, or all the files under a folder. You can specify the variable `path` to do so. 

Regarding the generated outputs:

* All the outputs will be stored under the folder of `path`, and if `path` is a file, the outputs will be stored in the parent folder of that file.
* We will directly extract features for all the MIDI files, and the feature files will be stored under the folder of `extracted_features`.
* If the symbolic format is `.abc`, `.krn`, `.ly`, `.mei`, and `.xml`, we will use [music21](https://web.mit.edu/music21/) to convert them into MIDI and use [jsymbolic](http://jmir.sourceforge.net/jSymbolic.html) to extract features. The converted files will be stored in `conversion` folder. For other file formats, we won't process them.
* Under the folder of `extracted_features`, there are two log files: `extract_features_log.txt` and `extract_features_error_log.txt`, which record all the information of a file either manage or fail to extract features. They can be used for debugging errors. 
* There is also a log file denoting all the standard output (`standard_output_log.txt`), which records: (1) How many files are within the folder; (2) how many are processed; and among all the processed files, (3) how many are MIDI files, and (4) how many manage to extract features; (5) how many processed files are in other formats; (6) how many of them manage to convert and (7) how many of them manage to extract features. 

You should run the script once you have cloned the project and install all the package via `pip install -r requirements.txt`, since the whole project already contains Jsymbolic and dozens of symbolic music under `media` folder for you to begin with.

For the details of what the specific functions, their inputs and outputs as well as all the parameters, please refer to the script.

## Connecting the Database
## How to Update the Jsymbolic Version
