**Instructions for setting up Traitable**

First, follow the instructions on this repo's [Conda Virtual Environments](https://github.com/jmkoch/Traitable-Traits_Pubs/wiki/Conda-Virtual-Environments) wiki page to set up a conda virtual environment (alternately, you can use whatever virtual environment you prefer and install django within it.).

Django should now be installed within your environment. 

Next, activate your virtual environment, and clone this repo. Then, follow the terminal commands below:

```
$ cd Traitable-Traits_Pubs   # navigate to this repo's location on your local machine
$ python manage.py makemigrations  
$ python manage.py migrate
$ python manage.py runserver  # django command to run Traitable locally
```

Now, open a web browser and go to [localhost:8000/admin/](localhost:8000/admin/). 

You are now in Traitable. The **Publications** link hosts publication .bib data, and the **Traits** link hosts taxonomic and trait .csv data. 

