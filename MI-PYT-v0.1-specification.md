_This is original specification for the semester project of [MI-PYT](https://github.com/CVUT/MI-PYT) (subject @ FIT CTU in Prague) which resulted into repocribro v0.1._

* Python-powered web application ([Flask](http://flask.pocoo.org) + [SQLAlchemy](http://www.sqlalchemy.org))
* Distributed as python package (will be on [PyPi](https://pypi.python.org/pypi)) and via GitHub
* Ability to extend via python packages (from [PyPi](https://pypi.python.org/pypi))
  * Extend web interface, functionality and/or CLI commands
* Functionality
  * User login via GitHub account (will create an account in app paired with GitHub account)
  * Each user has own page with details and list of (public) repositories in app
  * User can allow/forbid own GitHub repository within app
  * Each registered repository has own page with details and history, details are gathered via 
    [GitHub API](https://developer.github.com/v3/) and some are stored in DB
  * User can define if the repository page should be public, hidden (secret URL) or private 
    (logged owner and admins)
  * User has privileges (user/admin)
    * User = managing own repositories
    * Admin = managing everything
    * More roles can be created and privileges assigned to roles
  * Search repositories (by name, author, description, language, ...)
  * Administration zone
    * User management
    * Repositories management
    * Other settings including extension settings
  * Listening ([webhooks](https://developer.github.com/webhooks/)) for changes in repository:
    * ``push``
    * ``release``
    * ``repository``
  * REST API for search, repository detail and user detail (public content)
  * All/one repository check can be run as procedure (added to cron or runned at start of 
    the application)
* Documentation will be provided ([Sphinx](http://www.sphinx-doc.org/), [readthedocs](https://readthedocs.org))
* Everything what can be will be tested ([pytest](http://doc.pytest.org), [Travis CI](https://travis-ci.org), coverage)