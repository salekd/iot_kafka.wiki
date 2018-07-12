### Anaconda

https://conda.io/docs/user-guide/getting-started.html

```
echo ". /anaconda3/etc/profile.d/conda.sh" >> ~/.bash_profile
#echo "conda activate" >> ~/.bash_profile
```



***
### virtualenv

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
pip freeze > requirements.txt
```