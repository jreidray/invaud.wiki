# Invaud - The Flask-based inventory auditing webapp

The module *webapp* contains most of the function of Invaud, including the [[init]], [[database]], default [[views]], [[reports]] views, and [[auth]] views, as well as the *[[templates]]* folder containing HTML templates that Jinja renders. 

For small-scale LAN deployments, *start.py* is adequate and takes little to no configuration. This runs Invaud on the Flask development server, which is capable of SSL encryption (add ssl_context='adhoc' to the .env). This should run fine on any OS, as long as Python and Flask are installed. The development server is not fit for WAN deployments, though.

In that case, there is a WSGI interface for both the Flask backend and Apache frontend. When using this, be sure to configure the Apache config with your hostname, email, and SSL certificates. 

The .env is just a simple way to edit parameters across all the files. Be sure to change them to make sure it works & is secure. Both the start & wsgi scripts just read the values in as kwargs, so you can make any kind of global variables with Flask's `current_app.config['key'] = value` dictionary object.