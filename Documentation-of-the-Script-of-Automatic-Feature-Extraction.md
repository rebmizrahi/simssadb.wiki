## Overview

The functions for automatic feature extraction are located within the script of `feature_extracting.py`, under the folder of `feature_extraction`, which can extract features for either a single symbolic file, or all the files under a folder. 

## Usage

The script `feature_extracting.py` can be used as a command-line tool. To see the usage, please run `feature_extraction.py --help`. 

It is also used by the back-end of the database. Whenever there is a new symbolic file uploaded in the front end, it triggers the function and automatically extracts the features and saved in the database.

## Detailed functionality

* The main entry of the function is called `extract_features_setup`, which takes the jsymbolic `.jar` file, the jsymbolic configuration file, and extract features for the file(s) specified in the parameter of `--path`. 
* All the outputs will be stored under the folder of `--path`, and if `--path` is a file, the outputs will be stored in the parent folder of that file. All the following file names and folder names are located under the directory of `--path`.
* Features will be directly extracted for all the MIDI files, and they will be stored under the folder of `extracted_features`.
* If the symbolic format is `.abc`, `.krn`, `.ly`, `.mei`, and `.xml`, we will use [music21](https://web.mit.edu/music21/) to convert them into MIDI and use [jsymbolic](http://jmir.sourceforge.net/jSymbolic.html) to extract features. The converted files will be stored in `conversion` folder. For other file formats, we won't process them.
* Under the folder of `extracted_features`, there are two log files: `extract_features_log.txt` and `extract_features_error_log.txt`, which record all the information of a file either manage or fail to extract features. They can be used for debugging errors. 
* There is also a log file denoting all the standard output (`standard_output_log.txt`), which records: (1) How many files are within the folder; (2) how many are processed; and among all the processed files, (3) how many are MIDI files, and (4) how many manage to extract features; (5) how many processed files are in other formats; (6) how many of them manage to convert and (7) how many of them manage to extract features. Also, another log file called `conversion_error_log.txt` records (1) all the files that are not processed and (2) all the error messages where a file fails to convert into MIDI. 

You should be able to use the script as a command-line tool once you have cloned the project and installed all the package via `pip install -r requirements.txt`.

For the details of what the specific functions, their inputs and outputs as well as all the parameters, please refer to the script.

## Connecting the Database
We have set up a listener function (`run_jsymbolic`) in the database so whenever there is a new symbolic file uploaded through the front-end, we will catch the file and run `extract_features_setup` within `feature_extracting.py`. When the features are extracted, they will be saved in the DB feature table. All the paths of the feature files will be linked as well. These files can be displayed and downloaded from the front-end. For details, please refer to `signals.py`.

## How to Update the Jsymbolic Version
When there is a new jsymbolic version available, please replace the folder `jSymbolic_2_2_user` under `feature_extraction` into the newest version. Then, change the variables defined in `signals.py` and `update_jsymbolic.py` which specify the version of jsymbolic, `.jar` file path, config file path, and feature description file path. Afterwards, simply run `update_jsymbolic.py`, which will erase all the feature definitions and feature values in the database and re-extraction features using the new jsymbolic for all the symbolic files stored in the DB. 
### Note
Before you update the new version, please back up all the existing files (feature files, log files) within `symbolic_music` folder, since the files will be overwritten. The backed up files can be used for research archives, maybe uploaded onto cloud and saved as a URL in the DB (to be discussed later).

## Things to do for Deployment
Since we need to download the jsymbolic configuration file through the front end, we need to copy the configuration file from `feature_extraction/jsymbolic_2_2_user/` into `media/`; same action goes for jsymbolic definition file, which means we need to copy it from `feature_extraction/jsymbolic_2_2_user/` into `media/`.

Also, if jSymbolic is not working properly, always download the newest `2.2` version online to replace the local folder, since the file structure might be corrupted!