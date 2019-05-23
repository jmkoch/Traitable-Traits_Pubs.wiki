The following instructions are paraphrased from [this website](https://conda.io/docs/user-guide/tasks/manage-environments.html).

Please read through this entire doc before setting up your virtual environment.
# 
**How to set up a conda virtual environment**

The basic terminal command to create a conda virtual environment with no included packages is:

`$ conda create --name myvirtualenv`

(Replace 'myvirtualenv' with your desired env name).

(The terminal will ask if you want to proceed. Type y then hit return).

To include packages in your virtual environment, it's easiest/best to do so in one single command when creating the environment:

`$ conda create --name myvirtualenv pip django`

(This will create a virtual environment named 'myvirtualenv' with pip and django installed within it).

(Terminal will ask again if you want to proceed. Type y then hit return).

(Note: you can also install additional packages within your virtual env after it's been created).

When your environment has completed installing said packages, you should see in the terminal:
```
Preparing transaction: done
Verifying transaction: done
Executing transaction: done
```

**Activation/Deactivation**

`$ conda activate myvirtualenv`  #activates your environment

`$ conda deactivate myvirtualenv` #deactivates environment
