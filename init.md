# /invaud/webapp/\_\_init\_\_.py

This file initializes the webapp module by loading the different view blueprints into the Flask app object. It also registers all kwargs passed to it in the Flask.config built in dictionary to be used globally. `startServer` is imported into a start script and run with the necessary arguments to setup the server.