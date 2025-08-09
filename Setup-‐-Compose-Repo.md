One of the quickest and easiest ways to get up and running with Sadie is by using our [compose](https://github.com/project-sadie/compose) repository.

This includes everything you need for a fully fledged hotel.

### Services Included
* API backend
* WWW / CMS (frontend)
* Emulator (server)
* Client (nitro)
* Database (mysql)


### Step 1: Prepare your environment

On Linux
```
git clone https://github.com/project-sadie/compose
cd compose
sudo chmod +X ./cloneRepos
./cloneRepos
```

On Windows, you should be able to just use git bash and 
```
git clone https://github.com/project-sadie/compose
cd compose
./cloneRepos
```

### Step 2: Configuration

We need to make sure our config is correct before starting docker.

We recommend you check the following:
* appsettings.json (in SadieEmulator)
* .env (in www)
* .env (in api)

In nitro-react 
* public/render-config.json
* public/ui-config.json

You may need to rename these first to remove the .example suffix.

## Step 3: Start Docker

Run `docker-compose up` and you should have a fully working hotel.