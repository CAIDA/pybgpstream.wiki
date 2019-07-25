Use `stdeb` pip package to do all the work:
https://pypi.org/project/stdeb/

`pip3 install stdeb`

```bash
python3 setup.py --command-packages=stdeb.command sdist_dsc --with-python2=True --with-python3=True --no-python2-scripts=True bdist_deb
```