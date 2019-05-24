**General info/resources for django-import-export**

This module adds functionality to the admin interface to allow users to upload .csv files of trait data, and .bib files of publication data, to avoid having to manually enter data line-by-line (though that is still an available option). 

django-import-export is already implemented within Traitable. If you want to incorporate this module into other django projects / if you're recreating Traitable from scratch, the [official documentation](https://django-import-export.readthedocs.io/en/latest/getting_started.html) is helpful in understanding how django-import-export works / how to implement it.

Additionally, [this tutorial](https://simpleisbetterthancomplex.com/packages/2016/08/11/django-import-export.html) is helpful and concise in getting django-import-export set up. 

**Brief Overview of set-up steps**

After installing django-import-export (specific guidelines [here](https://django-import-export.readthedocs.io/en/latest/installation.html)), you'll need to do the following:

1. In **settings.py**, add 'import_export' to the list of INSTALLED_APPS
2. Create a file within your app(s) (In Traitable, there's a publications app and a Traits app) called **resources.py** and follow [this tutorial](https://simpleisbetterthancomplex.com/packages/2016/08/11/django-import-export.html) to correctly populate this file. 

3. Create a file within your app(s) called **forms.py** and follow the same tutorial above to correctly populate this file. 

4. Edit your admin.py script to incorporate your newly-created form(s) and resource(s), also detailed in the previously-linked tutorial.
