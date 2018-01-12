Key-value pairs are a flexible way to store metadata.
The script `Add Key Val` provides a number of ways to add key value pairs to datasets and images in OMERO.

## Running the script
1. Select a dataset
2. Click the run script icon [[/images/runscript_icon.png|Run script]]
3. Select `MIF > Add Key Val..`

## Adding global key-value pairs
A set of key-value pairs can be added to dataset and every image contained in the data set.
To do this add the line `# global key-value` to the Description field of the dataset and below this list the key-value pairs separated by a `:` .  

For example, to add details about the lab book include [home](Home.md)

	 # global key-value
	 labbook_ID  : 10 
	 labbook_page : 45 
The web client should look something like [Project Presentation](images/description_global_kv.png "Project")