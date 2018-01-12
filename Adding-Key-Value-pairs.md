Key-value pairs are a flexible way to store metadata.
The script `Add Key Val` provides a number of ways to add key value pairs to datasets and images in OMERO.

[Running the script](#running-the-script)

[Extracting k-v pairs from filenames](#extracting-key-value-pairs-from-filenames)

## Running the script
1. Select a dataset or several data sets (by holding shift/command).
2. Click the run script icon [[/images/runscript_icon.png|Run script]].
3. Select MIF > `Add Key Val..`.
4. Click the refresh icon [[/images/refresh_icon.png|Refresh]] to see the changes.

## Adding global key-value pairs
A set of key-value pairs can be added to dataset and every image contained in the data set. 
This is useful for including metadata common to the entire data set.  For example, the dataset may be of a single organism or the temperature may be the same.

To do this add the line `# global key-value` to the `Dataset Details`and below this list the key-value pairs separated by a `:` . 

For example, to add details about the lab book add the following to `Dataset Details` text box clicking on the edit icon [[/images/edit_icon.png|Edit]] . 

	 # global key-value
	 labbook_ID   : 10 
	 labbook_page : 45 

The web client should look something like [this](images/description_global_kv.png).

When the script is run the key-value pairs are added to the dataset(s) and to all the images contained in the dataset(s).

<<<<<<< HEAD
*** AdfThe key values can now be seen in the `Key-Value pairs` drop down.  For this example it should look like [this](images/result_global_kv.png)  
=======
The key values can now be seen in the `Key-Value pairs` drop down.  For this example it should look like [this](images/result_global_kv.png)  

## Extracting key value pairs from filenames
>>>>>>> 4378859774d307c88c51d9bc2c315d1c1d523815
