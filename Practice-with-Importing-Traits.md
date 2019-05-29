# Importing Trait Data (.csv format)

Navigate to the directory 'traitable-Traits_Pubs/input_data'. The file 'traits_example.csv' contains sample trait data to practice importing through Traitable. This file also serves as a general guideline for the appropriate Trait Data format. 

## Instructions for Importing Data

After setting up Traitable and running the server (directions for that [here](https://github.com/jmkoch/Traitable-Traits_Pubs/wiki/Setting-up-Traitable)), navigate to the blue 'Traits' section, and click on the bolded sublink 'Traits'.

This will direct you to a page where you can add data. You have two options for how to add data: 
1) the **Import** button allows you to attach a .csv file from your local machine to be uploaded. 

2) the **Add Trait +** button allows you to manually enter in trait data in a line-by-line manner. 

Click the **Import** button, and attach the **traits_example.csv** file. Then select 'csv' from the Format dropdown menu, and click **Submit**. 

Now you will be redirected to a page that says 'Here is a preview of the data to be imported'.

'Added the following trait(s)', followed by a list of the new trait records. 

From this page, you can navigate back to the Homepage, back to the Publications app, or you can add more publication data.

### General Notes:
If there is an issue with the importing of your data, try importing this sample .csv file to understand how/why this file's format is accepted / to give you debugging ideas for your own file.

Usually django's automated errors are helpful / intuitive to understand; however, sometimes the errors will not make sense. I have found stack overflow to be extremely helpful in addressing django errors verbatim. 

It is never a bad idea to read through the official Django documentation, and to seek out Django tutorials. Although having django experience/knowledge is not required to use Traitable, it is very helpful if you're interested in the development side of things/if you encounter errors not addressed in this repo.