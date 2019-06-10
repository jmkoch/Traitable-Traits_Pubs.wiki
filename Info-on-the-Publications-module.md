# Specific info about 'Publications'

Traitable incorporates code from the django-publications module within Lucas Theis's **django-publications** [github repository](https://github.com/lucastheis/django-publications).

If you are just planning on using Traitable's front end, you likely won't need to explore the django-publications repository. However, it can be a helpful resource for debugging purposes. This repo exists within this whole traitable_Traits-Pubs repository, so cloning this repo will be sufficient to obtain the django-publications code. 

If you are interested in setting up/building Traitable from scratch, however, you need to be aware of the following issues when setting up django-publications:

## Installing and setting up django-publications

**Note:** Again, this section is only necessary if you intend to set up Traitable from scratch.

First, follow the install instructions in the [README](https://github.com/lucastheis/django-publications) to set up django-publications.

Next, due to compatibility issues from when django-publications was created, you will need to make some minor changes to the source code, as follows.

1) Start by making your migrations (```$ python manage.py makemigrations```)

2) You should notice this error: 'ModuleNotFoundError: No module named 'django.core.urlresolvers''

Navigate to publications/models/orderedmodel.py (within the django publications repo directory you installed).

Then, remove line 30:

```from django.core.urlresolvers import reverse```

and replace it with the following line:

```from django.urls import reverse```

3) Rerun ```$ python manage.py makemigrations```

Now you should notice this error: 
 


