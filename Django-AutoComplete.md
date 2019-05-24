**Basic Info**

In Traitable, autocomplete functionality works for the citekey field within the Traits app, making it easier for users to link trait records to their associated publication records (within the 'publications' app). 

The django admin includes autocomplete functionality, with its **autocomplete_fields** variable.

Within Traits/admin.py, in the TraitAdmin class definition, the following line adds what we need:
```python
'autocomplete_fields = ['pub_reference']
```

The django-autocomplete-light (aka 'dal') module is helpful for adding additional autocomplete functionality, if needed. Its official documentation is [here](https://django-autocomplete-light.readthedocs.io/en/master/tutorial.html).


