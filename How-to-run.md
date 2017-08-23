## Script

The easiest way to run demo of this project is to use this script, that is setting up everything.

All You need is some linux machine with git and docker.

```
mkdir RestApi
cd RestApi
git clone https://github.com/exampleuser1234/RestApiDocker.git Docker
cd Docker
sed -i -- 's/<TOKEN>/<here_put_authentification_token>/g' Dockerfile
docker build --no-cache -t restapifinal .
docker run --net="host" -d -p 27017:27017 mongo
docker run --net="host" -p 5000:5000 restapifinal
```

Juste replace _<here_put_authentification_token>_ with real github token, and You're ready to go!


## Without script

If You insist on setting it up yourself, here are things that are important:

* in Environment.cs file You have to replave placeholder for real token
* Mongo db is expected to be on localhost on default port 27017


