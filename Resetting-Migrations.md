**Overview**

[Django Migrations](https://docs.djangoproject.com/en/2.2/topics/migrations/) allow users to edit their models. Migrations must be manually run anytime you make changes to your models, but sometimes you will need to manually 'reset' your migrations.

**When to Reset?**

You will need to reset the database migrations if you encounter the following error:  'Django operational error: no such table'. 

Additionally, [this tutorial](https://simpleisbetterthancomplex.com/tutorial/2016/07/26/how-to-reset-migrations.html) describes more scenarios in which it might be necessary to reset migrations. 

**How to Reset Migrations?**

1. Go through the 'migrations' folder within each app's folder (in Traitable there are two apps: Traits, and Publications) and remove everything **except** the __init__.py file.

2. Delete the .db (database) file within the Traitable directory. Note that this will remove all existing data in the database. (If you need to save your data before deleting the .db, use the Traitable admin's 'export' features to download a hard copy of the stored Publication and Trait records).

3. Run the following commands in your terminal:

```
$ python manage.py makemigrations
$ python manage.py migrate
```

Now you can rerun the Traitable server (```$ python manage.py runserver```) as usual.




