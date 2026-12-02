Configuration files for use with [Kometa](https://kometa.wiki/) to organize and customize Plex collections and other metadata.

## Running Kometa
1. Once logged into the Windows PC running Plex & Kometa, open Powershell (Windows menu > Powershell)
2. Enter the following command then press Enter to run it:
 
   `cd ~\Kometa; .\kometa-venv\Scripts\activate;`

### Examples of commands
Once you've started Kometa, you can run it with various commands to process Plex updates.

#### Run the entire configuration
This command will run Kometa without any specific instructions — load the entire config and process everything.

`python kometa.py -r`

#### Only run specific libraries
This command will run all the operations for the library or libraries you specifically name (e.g. Movies or TV Shows only), rather than the *entire* Plex installation. You can provide a single library name or a list of pipe-separated names.

`python kometa.py --run-libraries "Movies"`

`python kometa.py --run-libraries "TV Shows"`

`python kometa.py --run-libraries "Movies|Movies (4K)"`


#### Only run specific collections
This command will create and/or update only the collections you specifically list. It will still need to process the whole list of titles, in order to find matching movies.

`python kometa.py --run-collections "Collection Name"`

Replace `Collection Name` with a pipe-separated list of the actual collection names you want to process. This can be any manually-defined or automatically-generated collection.

`python kometa.py --run-collections "Alien"` or `python kometa.py --run-collections "Alien|Predator"`

#### Only run specific configuration files
There are multiple individual config files for each library:
1. `franchises.yml` to automatically create collections based on data from TheMovieDB.org (TMDb)
1. `collections.yml` to create manually-defined collections
    - TMDB has specific rules about what constitutes a collection, which generally do not allow for thematic/universe collections (like "Marvel Cinematic Universe") or loosely-related items
    - "Dumb" collections will just group the assigned items together and typically hide them from being shown as individual movies in the main library
    - "Smart" collections are either *filters* (which automatically update any time a new item matches the conditions, like runtime or year) or *builders* (which use external data like TMDb and update only when Kometa runs)
1. `metadata.yml` to override specific attributes of individual items, like title, description, year, labels, etc
    - The metadata file is not generally necessary, but would be useful if setting up a completely fresh Plex installation. It is currently disabled via the Kometa config file.

These files are currently hosted in this GitHub repository but can be downloaded to the Kometa configs folder on the PC and run locally[^localfiles].

To run specific files:

`python kometa.py --run-files "metadata.yml"`

or

`python kometa.py --run-files "franchises.yml"`

---

## Updating Kometa

On the `K` drive is a file named `UpdateKometa.bat` which will run the sequence of commands to install the latest updates.


[^localfiles]: If you do so, you need to update Kometa's `config.yml` to use `file` references instead of `repo` references and adjust the path accordingly.  
e.g. `file: config/configs/movies/collections.yml`  
instead of `repo: kometa/configs/movies/collections.yml`

