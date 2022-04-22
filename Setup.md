There are two ways to use Go Deploy

# Starting the server
## Docker (recommended)
Use the [official Docker image](https://github.com/mehdibo/godeploy-docker), there you will find a guide on how to start the Docker image or setup the whole stack using Docker compose

## From the source

### Compile
This is the long-ish- way, first start by cloning the latest version:
```sh
git clone --depth 1 --branch main https://github.com/mehdibo/godeploy.git
```

`cd` into the cloned repository and compile:
```sh
cd godeploy
make
```

This will result in 3 binaries:

`bin/console`:
This is the console to manage your Go Deploy instance

`bin/consumer`:
Consumer that will start handling deployment jobs

`bin/server`:
An HTTP server to listen on deployment requests and more, you can visit the API's documentation by going to `/docs`

### Configuration
All available configuration is passed on using environment variables.
You can use the shipped `.env` file as an example

You also need to have a `KnownHosts` file in the working directory where the `consumer` is running.
Make sure this file is readable and writeable.

### Start
After you finish building and configuration, all you need to do now is run `bin/server` and `bin/consumer`

# API
Go Deploy comes with an API to manage applications and deployments, currently there is no easy UI to use but a Swagger UI is included to make it easier to use the API.

### Create user
Before you can use the API, you need an admin account.

To create one, use the console:
```sh
bin/console new-user some_username
```
A new user will be created and a token will be generated.

Make sure you save this token somewhere safe, if you lose it you will have to generate another one.

### Use the API

After you setup the first admin account, you can head to `/docs`.

You have to put the credentials obtained from the previous step by clicking on the *Authorize* button and filling them in.