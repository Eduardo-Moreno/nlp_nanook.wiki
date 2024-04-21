Welcome to the nlp_nanook wiki!


## Virtual Environment
1. Create folder to allocate `virtualenv`

```
mkdir <FOLDER_NAME>
mkdir env_yms
```

2. Create virtual environment specifying Python version:

```
virtualenv --python="<PATH_PYTHON_VERSION_FOLDER>" "PATH_ENV_FOLDER"
virtualenv --python="/usr/bin/python3.10" "/home/bde/city_express_yms/cityexpress-yield-manager/env_yms"
```

3. Activate virtual environment

```
source <FOLDER_VIRTUALENV_NAME>/bin/activate
source env_yms/bin/activate
```

4. Activate virtualenv on Jupyter Notebook

Requires ipykernel `pip install ipykernel`

```
python -m ipykernel install --user --name=<VIRTUALENV_NAME>
python -m ipykernel install --user --name=env_yms
```