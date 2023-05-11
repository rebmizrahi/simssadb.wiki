## If the database is completely empty:
- This is true when you are able to host the SIMSSA DATABASE on your local machine, but when you select Browse, the database is empty and no results appear.

After you have *recursively* cloned this repo into your local computer, execute the following from the simssadb folder :
```console
./sample_data_for_SIMSSA_DB/Florence_164/add_all.sh
python3 sample_data_for_SIMSSA_DB/JSLDD/work_source_adder.py
python3 sample_data_for_SIMSSA_DB/RenComp7/work_source_adder.py
```
- Note that this may take a long time - over an hour, most likely two - since many files are being converted and their features extracted.