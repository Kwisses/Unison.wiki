# How to Develop API's

Unison uses strict object-oriented programming for implementing API's. Therefore, custom API's developed for the program must follow the below guidelines. The guidelines assume a full installation and already working copy of the program.

1. To develop a new API, create a new .py file in the projects "apis" directory with the name of your API. 

    Example: 

        `firefox_api.py`

2. Create a class with the name of your API that inherits the API class and initialize it.

    Example: 

        `class FirefoxApi(API): `

3. Initialize the class and its inherited class.

    Example: 
~~~~
        def __init__(self):
             super().__init__()
~~~~

4. Define your API's methods.

    Example:

~~~~
        def browse_site(self, query):
            if self.process:
                open_new_tab(self.browse_str.format(query))
~~~~

5. Add your API's imports (to the top of the file) and instance variables (inside __init__(self)).

    Example:

~~~~
    # Open a Firefox process
    from subprocess import Popen

    # Import default Api class
    from classes.api import Api

...

    def __init__(self):
        self.google_str = "www.google.ca/#q={}"
        self.browse_str = "www."
~~~~

6. Add additional comments and docstrings following [Google Style Python Docstrings](http://sphinxcontrib-napoleon.readthedocs.io/en/latest/example_google.html) format.

    Example:

~~~~
    def browse_site(self, query):
        """Open a new tab with query as the site.

        Args:
            query (str): Query for site search.
        """
        if self.process:
            open_new_tab(self.browse_str.format(query))
~~~~

7. Submit a pull request with details about what the API does and wait for approval.

For more information regarding the format of custom API's, check out Unison's [chrome_api.py](https://github.com/Kwistech/Unison/blob/master/apis/chrome_api.py) file located in the programs "apis" directory.