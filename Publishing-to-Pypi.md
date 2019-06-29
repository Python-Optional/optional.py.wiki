So that this process is not forgotten.

We have been using [Twine](https://pypi.org/project/twine/) to publish to PyPI.  

```
$ rm -rf dist/ build/
$ pip install twine
$ python setup.py sdist bdist_wheel
$ twine upload --repository-url https://test.pypi.org/legacy/ dist/*
username: <pypi test username>
password: <pypi test password>
$ twine upload dist/*
```