afin d uploader un package, il faut un compte sur https://pypi.org/

```
python setup.py sdist
python setup.py bdist_wheel --universal
twine upload dist/*
```