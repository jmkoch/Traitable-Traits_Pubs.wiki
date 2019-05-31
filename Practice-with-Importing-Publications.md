# Sample Publication Data (.bib format)
Navigate to traitable_Traits_Pubs/input_data within this repository. 
The file 'pubs_example.bib' contains sample publication data to practice importing through Traitable. (Note: this file links to the trait data in the trait_example.csv file that you can practice importing via [this link](https://github.com/jmkoch/Traitable-Traits_Pubs/wiki/Practice-with-Importing-Traits)).

This .bib file also serves as a general guideline for the appropriate Publication Data format. You will notice this is a very short and simple file. The file 'big_publications_example' is also a sample file that can be imported through the admin interface if you would like a more detailed file. 

## Instructions for importing data
After setting up Traitable and running the server (directions for that [here](https://github.com/jmkoch/Traitable-Traits_Pubs/wiki/Setting-up-Traitable)), navigate to the 'Publications' section, and click on the bolded sublink 'Publications'.

This will direct you to a page where you can add data. You have two options for how to import data: 
1) the 'Import Bibtex' button allows you to copy and paste the entire contents of any .bib file. Note that Traitable requires .bib files to include the publication's Title, Author, and Year. 

2) the 'Add Publication' button allows you to manually enter in publication data in a line-by-line manner. 

Click the 'import bibtex' button, and paste the contents of the **publications_example.bib** file into the empty "Bibliography" field, then click Import. 

Now you will be redirected to a page that says 'Successfully added __ publication(s)', followed by a list of the new publication records. 

From this page, you can navigate back to the Homepage, back to the Publications app, or you can add more publication data.

### General Notes:
If there is an issue with the importing of your data, try importing this sample .bib file to understand how/why this file's format is accepted / to give you debugging ideas.

Usually django's automated errors are helpful / intuitive to understand; however, sometimes the errors will not make sense. Sometimes the error will be as simply stated as 'Error with your import' - this could be due to a number of reasons (one of your publications is missing either the title/author/year; an unrecognized character; a misplaced {; etc.). After going through your file to ensure it looks right / looks comparable to the sample .bib file, if you are still encountering confusing errors, I have found stack overflow to be extremely helpful in addressing django errors. 
If the server stalls (for example, if you've tried importing data and nothing has happened/there's a bar along the bottom of the screen that says 'waiting for localhost:8000/admin', then something went wrong/there's an error in your .bib file. This is an example where django is not helpful in outputting error messages, so you will need to do some sleuthing to determine what the problem is.

It is never a bad idea to read through the official Django documentation, and to seek out Django tutorials. Although having django experience/knowledge is not required to use Traitable, it is very helpful if you're interested in the development side of things/if you encounter errors not addressed in this repo.