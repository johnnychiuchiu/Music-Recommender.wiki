## Overview
To create and save data to a local sqlite database, we will need three scripts to achieve this

* `schema.py`: define the table schema
* `create_db.py`: to call the predefined schema and create a local sqlite database
* `insert_data.py`: get the data frame and insert into the created database

## Steps

> database$ python create_db.py

> database$ python insert_data.py

## Script Content

`schema.py`

```
from flask import Flask
from flask_sqlalchemy import SQLAlchemy
import os

# Set db path
db_path = '../../data/song2.sqlite'

# initialized flask app
app = Flask(__name__)

# SQLAlchemy configuration
app.config['SQLALCHEMY_DATABASE_URI'] = 'sqlite:///' + db_path
app.config['SQLALCHEMY_TRACK_MODIFICATIONS'] = True

# Initialize the database
db = SQLAlchemy(app)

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
# read song data as dataframe
song_df = ReadData().readSongData()
       
# connect to sqlite database
conn = dbConn('../../data/song.sqlite')

# insert the dataframe into local database
song_df.to_sql(name='Song', con=conn, if_exists='replace', index=True) 
```