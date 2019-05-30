# Directory structure of Traitable

**Note:** If you want a more detailed description of these files, see [this link](https://github.com/jmkoch/Traitable-Traits_Pubs/wiki/Tips-for-Developing-Traitable)

```python
traitable_Traits_Pubs
    -db.sqlite3  # database file
    -requirements.txt  # file specifying django version
    -manage.py  # django-automated file; won't ever edit 
    -README.md  # github repo's README file
    -input_data  # directory housing sample input .csv and .bib files 
    -Traitable2   # subdir containing the project's settings
        -settings.py  # declares installed apps, allowed hosts, etc.
        -urls.py  _# specifies urls for Traitable_
        -wsgi.py  _# django-automated file; won't ever edit_
        -__init__.py  # django-automated file; won't ever edit
    -Traits  # app containing code for Traits
        -__pycache__  # automatically-created subdir; won't ever edit
        -migrations  # subdir that temporarily hosts migration instances
            -__pycache__  # automatically-created subdir; won't ever edit
        -templates  # subdir that hosts code for front-end welcome page
            -Traits 
                -welcome_page.html  # script that codes front-end welcome page
        -admin.py  # controls the Traits app's admin page
        -models.py  # controls all Trait models
        -forms.py  # controls all Trait forms 
        -resources.py  # adds helpful Traits-app features on admin interface
        -views.py  # contains code for the front-end welcome page
        -urls.py  # contains code for Traits-related urls
        -tests.py  # automatically-created by django; likely won't need to edit
        -apps.py  # contains code to configurate the Traits app
        -__init__.py  # automatically-created by django; won't need to edit
    -publications  # app containing code for publications 
        -views  # contains the views for publications
        -__pycache__  # generated automatically by django; won't need to edit
        -fixtures  # __
        -static  # __
        -templates  # directory containing __
        -tests  # directory containing test code for publications
        -urls.py  # file containing the project's urls
        -utils.py  # file containing code to populate the publication database
        -admin  # directory containing all admin code for publications
        -models  # directory containing all of publications' models
        -migrations   # directory __
        -templatetags  # directory __
        -admin_views  # directory containing all of publications' admin views
    
```