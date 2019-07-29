The *config* package is a YAML-based input reader that delivers high level objects. Input is a YAML file with multiple documents. When the file is read, a running list of documents is kept, and each new input document is used to update the previous document.

## Package Functions

* `config.open(file_name=None)`:
  returns a list of input sections (YAML documents); 
* `config.save(config_list, file_name)`:
  saves a list of documents in a YAML file

## Modules and Subpackages

* `config.py`: 
   - `Config class`: baseclass;

