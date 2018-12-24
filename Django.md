Django is a MVC framework library for python language. Django is used in development of this project. Some important Django commands are shown below.

### Django Commands Used In This Project

This command is to create a Django project in the current directory

```
django-admin startproject PROJECT_NAME
```

This command is to create an app in the current project. There can be any number of apps in a project.

```
python manage.py startapp polls
```

These commands are for starting the server. The default URL for the server is http://localhost:8000 in local but you can change the IP and the port for the server with the second command.

```
python manage.py runserver
python manage.py runserver 0.0.0.0:8000
```

This command is for starting testing. It runs the tests.py in the app directory and starts doing tests specified in the file.

```
python manage.py test APP_NAME
```