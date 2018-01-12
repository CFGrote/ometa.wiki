Key-value pairs are a flexible way to store metadata.
The script `Add Key Val` provides a number of ways to add key value pairs to datasets and images in OMERO.

## Running the script
1. Select a dataset or several data sets (by holding shift/command).
2. Click the run script icon [[/images/runscript_icon.png|Run script]].
3. Select MIF > `Add Key Val..`.

## Adding global key-value pairs
A set of key-value pairs can be added to dataset and every image contained in the data set. 
This is useful for including metadata common to the entire data set.  For example, the dataset may be of a single organism or the temperature may be the same.

<<<<<<< HEAD
To do this add the line `# global key-value` to the Description field of the dataset and below this list the key-value pairs separated by a `:` . 

For example, to add details about the lab book include the following to `Dataset Details` text box clicking on the icon. 
=======
For example, to add details about the lab book include:
>>>>>>> 978b5092da0982923504107cb145778397f708ce

	 # global key-value
	 labbook_ID  : 10 
	 labbook_page : 45 
<<<<<<< HEAD
The web client should look something like [this](/images/description_global_kv.png).

When the script os run the key-value pairs are added to the dataset(s) and to all the images contained in the dataset(s).

The key values can now be seen in the `Key-Value pairs` drop down.  For this example it should look like [this](/images/result_global_kv.png)  
=======

The web client should look something like [this](images/description_global_kv.png "Example of global key-val")
>>>>>>> 978b5092da0982923504107cb145778397f708ce
