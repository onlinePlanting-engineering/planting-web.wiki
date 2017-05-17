* Prerequisite, create log directory and assign to your current user
```
(env) ➜  planting-web git:(master) ✗ whoami
frankin
(env) ➜  planting-web git:(master) ✗ sudo mkdir /var/log/planting 
(env) ➜  planting-web git:(master) ✗ sudo chown frankin /var/log/planting
```

* Start application
```
cd plating-web
virtualenv env (create virtual python environment named 'env' in the root directory of planting-web)
./restart.sh
```