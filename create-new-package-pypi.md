## prérequis

afin d uploader un package, il faut un compte sur https://pypi.org/

créer un fichier a la racine avec les credentials

`nano ~/.pypirc`

qui contient

```
[pypi]
username = <username>
password = <password>
```

## upload

à la racine du répo

```
python setup.py sdist
python setup.py bdist_wheel --universal
twine upload dist/*
```


## nouvelle version

- changer la version dans setup.py

- supprimer l'ancienne distribution dans dist/

- puis executer 

```
python setup.py sdist
python setup.py bdist_wheel --universal
twine upload dist/*
```

