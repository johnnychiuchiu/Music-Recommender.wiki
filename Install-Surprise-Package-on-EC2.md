## Situation

On EC2, if we use 

> (condaenv) Music-Recommender|⇒ conda install scikit-surprise

> (condaenv) Music-Recommender|⇒ conda install scikit-surprise

It will have the following error message

```
* Collecting scikit-surprise==1.0.5 (from -r requirements.txt (line 39))
*   Using cached scikit-surprise-1.0.5.tar.gz
*     Complete output from command python setup.py egg_info:
*     Please install numpy>=1.11.2 first.
*     
*     ----------------------------------------
* Command "python setup.py egg_info" failed with error code 1 in /tmp/pip-build-3r_8nc9j/scikit-surprise/
```

## Here are the steps to install Surprise Package on EC2

> [ec2-user@ipxxx ~]$ pip install --upgrade setuptools

> [ec2-user@ipxxx ~]$ pip install cython

> [ec2-user@ipxxx ~]$ pip install numpy

**Install gcc**

> [ec2-user@ipxxx ~]$ wget http://security.ubuntu.com/ubuntu/pool/main/a/apt/apt_1.0.1ubuntu2.17_amd64.deb -O apt.deb

> [ec2-user@ipxxx ~]$ sudo yum install gcc

> [ec2-user@ipxxx ~]$ pip install scikit-surprise

* works

> [ec2-user@ipxxx ~]$ pip install -r requirements.txt
