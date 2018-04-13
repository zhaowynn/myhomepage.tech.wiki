### 1. add user
```
> use mydb
switched to db mydb
> db.createUser({user: 'username',pwd: 'password',roles: [{ role: 'readWrite', db:'mydb'}]})
Successfully added user: {
 "user" : "username",
 "roles" : [
  {
   "role" : "readWrite",
   "db" : "mydb"
  }
 ]
}
```
**Note**: the username and password isn't server's, can be set freely.

### 2. shutdown MongoDB
```
> use admin
switched to db admin
> db.shutdownServer()
```

### 3. startup MongoDB
`sudo /usr/local/mongodb/bin/mongod --fork --dbpath=/data/db --syslog --port=27017 --bind_ip 127.0.0.1,135.0.1.20`

### 4. test connection

```python
import pymongo
client = pymongo.MongoClient("mongodb://username:password@135.0.1.20/mydb")
db = client.mydb
print db.record.count()
```

### 5. shell connection
`mongo --username username --password password --host 135.0.1.20 --port 27017 --authenticationDatabase mydb`

**Note**: when local MongoDB version lower than remote server, connection maybe failed.