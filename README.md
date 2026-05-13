### Loading Data From APIs
This repository shows the process of loading data from an API url using python then converting it to a dataframe and eventually into a csv file.
## Loading data from a URL
This step is the initial step of loading the data from the online link.
Using the requests library we are able to communicate with the source of data from the url. 
We then parse the data to JSON format for easy manipulation.

## Converting the data to a dataframe
In this step the json data is converted int a dataframe. 
Using a library in python known as Pandas which is very useful in handling large amounts of data. 
After the conversion the data can now be manipulated and cleaned if necessary.

## Adding the data to a CSV file
After all the steps of data manipulation is done, it is now transformed into a csv file using a feature in dataframes `to_csv`
