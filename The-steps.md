# Les étapes du workshop django

## step-0 | Let's begin with a package

À cet étape, on a une simple app django avec une seule page sur laquelle un message de la résistance vous demande de développer une plateforme permettant de gérer les troupes. C'est indispensable pour tenir tête à l'Empire qui a déjà une application rails !

*TODO*: On commence par voir comment installer un nouveau paquet afin d'avoir la possibilité d'utiliser les classes de bootstrap4. 

```
pip install django-bootstrap4
```

Et on ajoute la référence `bootstrap4` dans les `INSTALLED_APPS` du fichier `settings.py`.


## step-1 | Let's define some models

Nous sommes prêts à travailler sur les modèles de la plateforme. Les modèles sont décrits dans le fichier `models.py`. La technique et la syntaxe ressemblent à celle d'un rails.

https://docs.djangoproject.com/fr/2.0/topics/db/models/

Le premier modèle s'appellera `Soldier`. Il est défini par un nom (string), sa force (number) et son âge. Si vous le souhaitez, vous pouvez également permettre de lui attribuer un commentaire (text).

TODO
create Model definition
Create superuser account for django admin
Create data in admin
Create fixture (see next line)


python manage.py dumpdata resistanceapp.Soldier --indent=4 > resistanceapp/fixtures/soldiers.json

delete data
load fixture

