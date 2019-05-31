# Importing Trait Data (.csv format)

Navigate to the directory 'traitable-Traits_Pubs/input_data'. The file 'traits_example.csv' contains sample trait data to practice importing through Traitable. This file also serves as a general guideline for the appropriate Trait Data format. You will notice this file is very short; it's meant to be a simple guide. For a better idea of a full data entry, see the file named 'big_trait_example' - you can also import this through the Trait admin page. 

**IMPORTANT**: When importing Trait data, the traits need to match existing publications in the Traitable database. In other words, publication-data needs to be added to Traitable before adding trait data. The data entries in traits_example.csv match up to the publication data in 'pubs_example.csv' (detailed [here](https://github.com/jmkoch/Traitable-Traits_Pubs/wiki/Practice-with-Importing-Publications)), so before importing this trait csv file, import the above publication data. Then, you will be able to import this Trait data smoothly.

## Instructions for Importing Data

After setting up Traitable and running the server (directions for that [here](https://github.com/jmkoch/Traitable-Traits_Pubs/wiki/Setting-up-Traitable)), navigate to the blue 'Traits' section, and click on the bolded sublink 'Traits'.

This will direct you to a page where you can add data. You have two options for how to add data: 
1) the **Import** button allows you to attach a .csv file from your local machine to be uploaded. 

2) the **Add Trait+** button allows you to manually enter in trait data in a line-by-line manner. Note that if you use this method, you can add a publication data entry in parallel, using the '+' button by the citekey field.

Click the **Import** button, and attach the **traits_example.csv** file. Then select 'csv' from the Format dropdown menu, and click **Submit**. 

Now you will be redirected to a page that says 'Here is a preview of the data to be imported'. You click confirm here, and then the data will be uploaded.

Now you should see a page stating 'Added the following trait(s)', followed by a list of the new trait records. 
From this page, you can navigate back to the Homepage, back to the Publications app, or you can add more publication data.

### General Notes:
Trait data .csv files **MUST** begin with a column with header 'id' and with all empty rows beneath. This is required for the django database to be populated correctly. Look at the sample trait data for reference (input_data/traits_example.csv and input_data/big_trait_example.csv)

If there is an issue with the importing of your own data, try importing this sample .csv file to understand how/why this file's format is accepted / to give you debugging ideas for your own file.

Usually django's automated errors are helpful / intuitive to understand; however, sometimes the errors will not make sense. I have found stack overflow to be extremely helpful in addressing django errors verbatim. 

It is never a bad idea to read through the official Django documentation, and to seek out Django tutorials. Although having django experience/knowledge is not required to use Traitable, it is very helpful if you're interested in the development side of things/if you encounter errors not addressed in this repo.

You probably noticed that the sample trait data is very minimal. There is an additional sample trait data file called 'big_trait_example', that contains a single trait data entry with many more variables. This file is a nice reference point for if you have more detailed plant data. Currently, Traitable's Traits app only has variables defined for genus, species, fruit type, and isi. The motivation here was to keep it simple while building Traitable.
If you need to add more trait variables, please see the [Tips for Developing Traitable](https://github.com/jmkoch/Traitable-Traits_Pubs/wiki/Tips-for-Developing-Traitable) wiki page, where I give detailed descriptions of the files within Traitable. This will guide you in adding more variables as needed. 