https://conda.io/docs/user-guide/getting-started.html

http://virtualenvwrapper.readthedocs.io/en/latest/

```
pip install virtualenv
pip install virtualenvwrapper
mkdir ~/Envs
```

```
export WORKON_HOME=~/Envs
source /anaconda3/bin/virtualenvwrapper.sh
```

```
mkvirtualenv iot_kafka
lsvirtualenv
workon iot_kafka
deactivate
```

```
pip install paho-mqtt
pip freeze
```