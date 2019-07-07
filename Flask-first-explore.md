# First Explore
## Set up Flask for Development

This guide will follow the same structure in git repository

```
|- __pycache__
|- app_home
|- config
|- static
|- templates
|- README.md
|- app.py
|- wsgi.py
```

***

# Explore Development ENV

let's take a look in `config` folder

```
.
..
...
|- app_home
|- config
   |- dev.py
   |- __pycache__
|- static
.
..
...
```

in `dev.py`, We had already set up Development Environment as following;


```
class Development(object):
  """
  config for development ENV
  """

  ENV = 'development';
  DEBUG = True;
  TESTING=True; 
  static_url_path='/static';
  template_folder='templates'

  def __init__(self):
    pass;
```
By setting `DEBUG = True`, This will show errors' details when something went wrong. ENV settings will be called by `app.py` which will be explained later.

***

# Explore Home page

** not finished **