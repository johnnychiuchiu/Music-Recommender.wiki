## Overview
To create and save data to Amazon RDS, we will need three scripts to achieve this

* `schema.py`: define the table schema
* `create_db.py`: to call the predefined schema and create a new table on RDS
* `insert_data.py`: get the data frame and insert into the created table

## Steps

* Create a mySQL RDS instance on AWS 
* get the following information from RDS
    * DATABASE_URL: mysql+pymysql://USER:PASSWORD@HOST:PORT/DBNAME
    * HOST    
    * USER
    * PASSWORD
    * DBNAME
    * PORT: usually 3306

* set global environment variable from command line

> database$ export DATABASE_URL=mysql+pymysql://USER:PASSWORD@HOST:PORT/DBNAME

> database$ export HOST=myhost

> database$ export USER=myuser

> database$ export PASSWORD=mypassword

> database$ export DBNAME=mydbname

> database$ export PORT=3306

* Create table on RDS

> database$ python create_db.py

* Insert data to the created table on RDS

> database$ python insert_data.py

## Script Content

`schema.py`

```
from flask import Flask
from flask_sqlalchemy import SQLAlchemy
import os

class Config(object):
    """using the global variable saving in command line"""
    SECRET_KEY = os.environ.get('SECRET_KEY') or 'secret-key'
    SQLALCHEMY_DATABASE_URI = os.environ.get('DATABASE_URL')
    SQLALCHEMY_TRACK_MODIFICATIONS = False

application = Flask(__name__)
application.config.from_object(Config)
db = SQLAlchemy(application)

lass Song(db.Model):
    """create a table name Song with the following schema"""
    __tablename__ = 'Song'

    index = db.Column(db.Integer, primary_key=True, autoincrement=True)
    user_id = db.Column(db.String(80), nullable=False)
    song_id = db.Column(db.String(80), nullable=False)
    listen_count = db.Column(db.Integer)
    title = db.Column(db.String(80), nullable=False)
    release = db.Column(db.String(80), nullable=False)
    artist_name = db.Column(db.String(80), nullable=False)
    year = db.Column(db.Integer)
    song = db.Column(db.String(80), nullable=False)

    def __repr__(self):
        return '<User %r>' % self.user_id
```


`create_db.py`

```
from schema import db

if __name__=='__main__':
    # create a new table scheme as defined in the schema script
    db.create_all()
```


`insert_data.py`

```
from schema import db

# read song data as dataframe
song_df = ReadData().readSongData()
       
# insert the dataframe into RDS database
song_df.to_sql("Song", db.engine, if_exists='replace', index=False)

```