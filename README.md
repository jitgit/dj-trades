## Setup


```shell
set PROJECT_DIR=C:\Dev\Repo\Github\jitgit\dj-trades
set PYTHON_VERSION=3.12.11
set CONDA_ENV_NAME=dj-trades
cd %PROJECT_DIR%
conda create --name %CONDA_ENV_NAME% python=%PYTHON_VERSION%
conda activate %CONDA_ENV_NAME%

pip install uv
```