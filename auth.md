# /invaud/webapp/auth.py
These are all the authorization views. \_\_init\_\_.py defines the prefix to all the views as /auth/.

## authorized -> Boolean
Returns true if the username & password from the session cookie created at /auth/login/ matches the username and password defined in the [.env](../blob/main/.env). Used in almost all other views at the return statement in ternary form like: `return render_template("template.html") if authorized() else redirect(url_for('auth.login'))` to only allow entry if logged in; else, redirecting to the login page. Some views setup though require `if authorized():` before because changes happen to the database before the return statement. 

## /auth/ -> authRoot -> auth.login
Redirects to the login page.

## /auth/login/ -> login -> login.html OR views.homeView IF authorized
Has the username and password field. When POST, creates a session cookie. If that session cookie matches the [.env](../blob/main/.env) username and password, then you'll be redirected to the homepage and may proceed to the site. All pages redirect here if not logged in.

## /auth/logout -> logout -> views.homeView
Clears the session cookie, which redirects to the home screen; which, since unauthorized, will redirect back to /auth/login/.
