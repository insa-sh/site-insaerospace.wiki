# Développement

## Création d'un environnement virtuel

<code>python3 -m venv env</code>

## Lancement de l'environnement virtuel nommé env
- Être dans le dossier racine du projet

**Sur Linux :**
<code>source env/bin/activate</code>
**Sur Windows:**
<code>env\Scripts\activate</code>

## Désactivation de l'environnement virtuel
<code>deactivate</code> (depuis l'environnement virtuel activé)

## Installer Django
<code>python3 -m pip install django==5.1</code>

## Run le projet en local
- Aller dans le dossier où se trouve le fichier **manage.py**
- <code>python3 manage.py runserver</code>