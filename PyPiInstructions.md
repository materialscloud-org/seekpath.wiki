Instructions on how to upload a package on PyPi
===============================================

Since I always forget, here are some instructions:

First, update ``__version__`` in the code, commit and create a new tag 'vX.X.X' (remember to push it). Then:

1. ``pip install twine`` (only once)

2. create ``~/.pypirc``:

    [distutils]
    index-servers =
      pypi
      pypitest

    [pypi]
    repository=https://pypi.python.org/pypi
    username=gio.piz
    
    [pypitest]
    repository=https://testpypi.python.org/pypi
    username=gio.piz

3. ``python setup.py sdist bdist_wheel``

4. first time: register project (here for test PyPi):

   ``twine register -r pypitest dist/seekpath-X.X.X.tar.gz``

   ``twine register -r pypitest dist/seekpath-X.X.X-py2-none-any.whl``

4. upload the package

   ``twine upload -r pypitest dist/*``

5. to test:
   ``pip install -i https://testpypi.python.org/pypi seekpath``

If all works, do the same on the main repo (remove ``-r`` options or ``-i`` options of pip).