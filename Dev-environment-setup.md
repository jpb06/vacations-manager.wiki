The solution currently relies on mongodb for persistence. This means we will have to install mongodb on our dev computers.

Here is a short guide to setup your devenv.

# Step 1: Install mongodb.

The easiest is to head directly to mongodb website using this link:

[https://www.mongodb.com/download-center/community](https://www.mongodb.com/download-center/community)

Choose the community server, current release.
On windows, the installer will setup mongodb as a windows service (MongoDB Server). It will also MongoDb Compass, which is an application to connect and manage databases as well their collections.

# Step 2: Test mongodb!

This one should be easy enough. All you have to do is check if the service is running and then launch compass, which is setup to connect locally by default, using port 27017 (default for mongodb daemon).
You should see a list of database on the left (admin and config are system collections, more about them later). You can rightaway create a database and collections, as well as insert data in these collections. Neat!

# Step 3: Understanding mongodb security.

Mongodb accepts all operations by default (read/write for everyone). This kind of behavior is kind of O.K for pure dev purposes, even if not ideal. That is why you could connect so easily to the daemon using Compass.

Of course, our solution will be running as securely as possible, and therefore, mongodb daemon will have roles based restrictions.
We mainly have two types of restrictions:
- The connections restriction, which basically only grants access to predefined accounts.
- The operations types restrictions, which work at the database level, and allow or deny read or write on the related database. That way, a specific user may only have access to one database, and perhaps even as a readonly resource.

# Step 4: Mongodb and Vacations-manager.

In order to use our frontend API, you will need to create a json file in `./src/config` folder, that would will name `dev.config.json`. This file will contain this definition:

```
{
   "srvIPAddress": "127.0.0.1",
   "expressListeningIPAddress": "",
   "srvURLs": "http://localhost:4200",
   "mongodbPort": "27017",
   "mainDb": "vacationsapp",
   "rsaVaultDb": "vault-db",
   "mainDbUsername": "",
   "mainDbPassword": "",
   "rsaVaultDbUsername": "",
   "rsaVaultDbPassword": "",
   "mongoAuthDb": ""
}
```

You can see here an example of very basic configuration, with no authentication. Let's review a bit all these properties:
- **srvIPAddress** : That one is easy enough. That's the IP adresss of the server hosting our mongodb instance. In a dev environment, this will be localhost (aka the local loop, 127.0.0.1).
- **expressListeningIPAddress** : That one has only some use in the production environment, really, so let's just skip it for now. 
- **srvURLs** : The url of the service. May be an array. 
- **mongodbPort** : That one is pretty important. It's the port mongodb daemon is listening to. Default is 27017.
- **mainDb** : This defines the main database used by our vacations app. Put here whatever you want, that matches with the database you created using Compass to store the app data.
- **rsaVaultDb** : This defines the database used by rsa-vault, which is a little tool to provide rsa keys automatically and ensure the app always uses fresh ones.
- **mainDbUsername** and **mainDbPassword** : Credentials of the user having read/write rights on the vacations main db. Left empty if there is no roles based restrictions on the mongodb instance.
- **rsaVaultDbUsername** and **rsaVaultDbPassword** : Credentials of the user having read/write rights on the database used by rsa-vault to store generated keys. Left empty if there is no roles based restrictions on the mongodb instance.
- **mongoAuthDb** : That one defines the database used to store roles based restrictions data. It's typically the Auth database.

Once you saved that file, you should be able to build the API just fine. In case you're curious, there is a gulp task defined to copy that `dev.config.json` file and save it as `current.config.json` in the same folder.
It shall then copy it in the dist folder.

That is of course for the dev build task. For the production build task, the same operation will be made, but using `prod.config.json` as source.

# Step 5: Cool. But what if I want to properly setup mongodb, using roles based restrictions?

Uhoh.
Well, in that case you will need to have some fun with commands.

## Launch mongodb shell

Here we go. You will need to launch the shell by command line. I will assume here you're on a x64 windows environment.

```
cd  C:\"Program Files"\MongoDB\Server\4.0\bin
./mongo mongodb://localhost:27017 
```

These two commands allow to access the shell.

## Next step is to create a master user

```
db.createUser({
	user: "myuser",
	pwd: "password",
	roles: [ { role: "userAdminAnyDatabase", db: "admin" } ]
})
```

We say here we want to create a user named `myuser`, using the password `password` and to set admin rights on all databases, save for `admin` and `config` system databases. Incidentally, we save this user config in the admin database.

## Let's now grant our user the root role:

```
use admin
db.auth("user", "password")
db.grantRolesToUser('user',[{ role: "root", db: "admin" }])
```

We first switch to the admin database. We then login. And finally we grant the rool role to our user.

## Phew! Almost there. Now we would like to grant rights on a particular db for a new user

```
db.createUser({
  user: "vacationsuser",
  pwd: "mysuperpassword",
  roles: [ { role: "readWrite", db: "vacations-app" } ]
  }
)
```

Here, I asked mongodb to create the user `vacationsuser`, using the password `mysuperpassword`, and to grant it read/write authorizations on the database `vacations-app`.


We're done!
Have questions? Shout!