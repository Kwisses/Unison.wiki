# How to Develop Modules

Unison uses strict object-oriented programming for implementing modules. Therefore, custom modules developed for the program must follow the below guidelines. The guidelines assume a full installation and already working copy of the program.

1. To develop a new module, create a new .py file in the projects "modules" directory with the name of your module. 

    Example: 

        `itunes_controller.py`

2. Create a class with the name of your module that inherits the Module class and any other classes it inherits (E.g. custom-made API's) and initialize them.

    Example: 

        `class iTunesController(Module): `

3. Initialize your class and the Module class by passing the name of your module and the verbs that will be associated with calling it. **Make sure your verbs are not already taken by other modules or else it will not work!**

    Example: 
~~~~
        def __init__(self):
            Module.__init__(self, name=iTunesController.__name__,
                verbs=["itunes", "play", "stop"])
~~~~

4. Define your modules' methods.

    Example:

~~~~
        def play_song(self, query):
            if self.process:
                play(self.play_str.format(query))
~~~~

5. Add your modules' imports (to the top of the file) and instance variables (inside __init__(self)).

    Example:

~~~~
    # Open an iTunes process
    from subprocess import Popen

    # Import default module class
    from classes.modules import Module

...

    def __init__(self):
        self.play_str = "play: "
        self.play = False
~~~~

6. Add additional comments and docstrings following [Google Style Python Docstrings](http://sphinxcontrib-napoleon.readthedocs.io/en/latest/example_google.html) format.

    Example:

~~~~
    def play_song(self, query):
        """Play a song from iTunes.

        Args:
            query (str): Song to be queried
        """
        if self.process:
            play(self.play_str.format(query))
~~~~

7. If your module works, submit a pull request with details about what the module does and wait for approval.

For more information regarding the format of custom modules, check out Unison's [chrome_browser.py](https://github.com/Kwistech/Unison/blob/master/modules/chrome_browser.py) file located in the programs "modules" directory.