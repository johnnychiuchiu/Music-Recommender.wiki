This page contains the steps I took to deploy the app to AWS EC2

## 1. Create EC2 on AWS platform

* Download the private pem

## 2. Connecting to EC2 instance from terminal


> mycomputer|⇒ cd ~/.ssh

> mycomputer|⇒ mv ~/Desktop/aws-yourkey.pem .

> mycomputer|⇒ chmod 400 aws-musicproject.pem

> mycomputer|⇒ ssh -i "~/.ssh/aws-yourkey.pem" ec2-user@yourec2dnsurl.compute.amazonaws.com      

## 3. Install package on EC2

**Install yum and git**

> [ec2-user@ipxxx ~]$ sudo yum update

* update something
* amazon linux use yum as package manager
 
> [ec2-user@ipxxx ~]$ sudo yum install git

* to install git on EC2

**install miniconda for virtualenv**

> [ec2-user@ipxxx ~]$ wget https://repo.continuum.io/miniconda/Miniconda3-latest-Linux-x86_64.sh

> [ec2-user@ipxxx ~]$ chmod +x Miniconda3-latest-Linux-x86_64.sh 

> [ec2-user@ipxxx ~]$ bash Miniconda3-latest-Linux-x86_64.sh  

* following all the steps
* for the change to become active, you have to open a new terminal

**create key for github**

> [ec2-user@ipxxx ~]$ ssh-keygen -t rsa -b 4096

> [ec2-user@ipxxx ~]$ cat .ssh/id_rsa.pub

* copy the key to github  

## 4. Set up connection on Github
  
* go to github settings -> Deploy keys
* add the key to github

## 5. Set up environment and clone from github

> [ec2-user@ipxxx ~]$ git clone https://github.com/johnnychiuchiu/Music-Recommender.git

**Create virtualenv using conda**

> [ec2-user@ipxxx ~]$ conda create -n musicproject python=3

> [ec2-user@ipxxx ~]$ source activate musicproject

> [ec2-user@ipxxx ~]$ pip install -r requirements.txt

## 6. Final set up on EC2
   
* In security group add inbound rules add a new inbound rules. we want to add custom TCP, port as 5000 and source as is my Ip or anywhere
* change the last line in application.py 
```
if __name__ == '__main__':
    application.run(host='0.0.0.0')
```

> (musicproject)[ec2-user@ipxxx ~]$ python application.py
  
* add :5000 after the public DNS taken from aws




