# Installation Options
This installation guide covers installing Insight and its required packages from source. Compiled versions of Insight are available under [releases](https://github.com/Nathan-LS/Insight/releases) for Windows and Linux and include all of the necessary packages and SDE database. If you are unfamiliar with installing packages and running applications on the Python Interpreter in Linux consider using the compiled versions.

# Table of Contents
- [Installation Options](#installation-options)
- [Table of Contents](#table-of-contents)
- [Requirements (installing from source)](#requirements--installing-from-source-)
- [Installation steps](#installation-steps)
    - [Cloning the project and making your virtualenv](#cloning-the-project-and-making-your-virtualenv)
    - [Installing Required Packages](#installing-required-packages)
    - [SDE database and cleaning files](#sde-database-and-cleaning-files)
    - [Configuration Steps](#configuration-steps)
      - [Discord](#discord)
      - [EVE Developer](#eve-developer)
- [Running Insight](#running-insight)
    - [Inviting your new bot](#inviting-your-new-bot)
- [Further Reading](#further-reading)

# Requirements (installing from source)
* Python 3.6+ (prior versions of python will not work)
* Packages in requirements.txt
* Docker
* The latest [sqlite-latest.sqlite.bz2](https://www.fuzzwork.co.uk/dump/) from Fuzzwork
* Git

# Installation steps
This guide will step you through setting up Insight on a Ubuntu server. It is strongly recommended to use Linux over Windows as you will need Docker to make the Swagger Client library. You will be unable to run Docker with Windows 10 Home as Windows 10 professional is required. 

Note: A recent version of Ubuntu 18.04+ is recommended as python 3.6 is included in the default repositories and does not require additional steps to install. You will need to build python 3.6 from source if your Linux distro only includes an earlier version of python in the repositories.  

Let's start by making sure have all of the required packages needed to run Insight:
```
sudo apt-get update
sudo apt-get install curl git python3 python3-pip python3-venv
```
When you run the command 
```
python3 -V
```
You should see:
```
Python 3.6.5
```
Note: Insight requires at least Python 3.6. Earlier versions of Python (3.5, 3.4) will not work.

### Cloning the project and making your virtualenv
Navigate to where you wish to keep the Insight Project and make a new project directory. In this example we will create a folder in the currently logged in user's home directory to store files.
```
mkdir ~/InsightProjectFiles
cd ~/InsightProjectFiles
```
Clone the project from Github:
```
git clone https://github.com/Nathan-LS/Insight.git
```
Let's create a python virtual environment in the Insight project directory and activate it. A virtual environment allows the user to install python packages to a virtual environment on a per-project basis without installing them to the global python environment. 
```
cd Insight
python3 -m venv venv
source venv/bin/activate
```

### Installing Required Packages
We are now ready to start installing required packages to our activated virtual environment. First, we need to install the Swagger python-client using Docker. To install Docker Community Edition from Docker's official repos, visit [Docker Ubuntu Install Guide](https://docs.docker.com/install/linux/docker-ce/ubuntu/#set-up-the-repository) before proceeding.


Once docker is installed we are ready to begin making our swagger client. This command will download the Swagger Docker image and make a python client according to the latest CCP ESI release. Optionally see [CCP Codegen Blog](https://developers.eveonline.com/blog/article/swagger-codegen-update) for more info.
You may need to precede the command with ```sudo``` if you get permission errors.

```
docker run --rm -v ${PWD}:/local swaggerapi/swagger-codegen-cli generate -i "https://esi.tech.ccp.is/_latest/swagger.json" -l python -o /local/python-client
sudo chown -R $USER python-client
cd python-client
```

Now we will install the python-client to the venv.
```
python3 setup.py install
cd ..
```

Now we will install the remaining packages specified in Insight's requirements.txt file with the following command.
```
pip3 install -r requirements.txt
```

### SDE database
Download and extract the latest SDE sqlite database archive from Fuzzwork.
```
wget https://www.fuzzwork.co.uk/dump/sqlite-latest.sqlite.bz2
bunzip2 sqlite-latest.sqlite.bz2
```

### Configuration Steps
We now need to create Discord and CCP Developer applications.

Open the file **Insight/default-config.ini** in a text editor or run this command if using the command line interface:
```
nano Insight/default-config.ini
```

#### Discord
Navigate to [Discord Applications](https://discordapp.com/developers/applications/me) in a web browser, click **My Apps** and then **New App**.

Name your app and provide a description. No redirect URL is required. After clicking **Create App**, select **Create a Bot User**.

Check **Public Bot** and uncheck **Require OAuth2 Code Grant**

Click **click to reveal** next to **Token** under the Bot settings. Copy this token down and paste it into the correct section in your config file as seen below:

```
[discord]
token = YourDiscordAppTokenGoesHere
;required - Create a new Discord app at https://discordapp.com/developers/applications/me and set token to your App's token

```

#### EVE Developer
Insight requires an EVE Application to access user contacts for use in cap radar feeds. Navigate to [Create New App](https://developers.eveonline.com/applications/create).

Provide a name and description for your app and select **Authentication & API Access** for **Connection Type**

In the **Permissions** pane make sure the following scopes are listed under **Requested Scopes List**:
* esi-characters.read_contacts.v1
* esi-corporations.read_contacts.v1
* esi-alliances.read_contacts.v1

Specify ```https://localhost/InsightCallback``` as your **Callback URL**. After authenticating, Discord users will be redirected to your callback URL. You can modify the URL to point to your website if you host a custom landing page, otherwise the user will simply be directed to a blank page on localhost after which they paste the given callback URL into the Discord direct message. 

Click **Create Application**, and then view your newly created application. Copy and paste the **Client ID:**, **Secret Key**, and **Callback URL:** into the appropriate sections in your open configuration file like so:
```
[ccp_developer]
client_id = ExampleClientIDGoesHere
secret_key = ExampleSecretKeyGoesHere
callback_url = ExampleCallbackURLGoesHere
;required - Create a new CCP Application at https://developers.eveonline.com/applications/create with the following scopes:
;esi-characters.read_contacts.v1
;esi-corporations.read_contacts.v1
;esi-alliances.read_contacts.v1
```

Save and rename your configuration file to **config.ini**, moving it to the current directory. If you are using nano and the CLI, type **'CRTL-X'**, **'Y'**, **'ENTER'** and run the command:

```
mv Insight/default-config.ini config.ini
```


# Running Insight
Congratulations! You are now ready to run Insight! To start Insight using your virtual environment run:

```
python3 Insight -api
```
Insight will now start and begin importing data from the SDE. On initial runs it can take up to 10 minutes to import everything. It is recommended to always start Insight with the **-api** flag as this will force a recheck of the SDE and ESI indexes and download any missing data. Note: Running with the **-api** flag does not re-import everything, only missing pieces.

### Inviting your new bot
You need your Discord application's client ID found [here](https://discordapp.com/developers/applications/me) to invite your newly created bot. Select your Discord application and copy down the **Client ID**.

Edit the following URL to include your **Client ID**. Navigating to this URL will allow users to invite the bot to their server.
```
https://discordapp.com/api/oauth2/authorize?client_id=ClientIDGoesHere&permissions=0&scope=bot
``` 

# Further Reading
* [Running Insight in the background with Ubuntu](https://github.com/Nathan-LS/Insight/wiki/Running-Insight-in-the-background(Ubuntu)#running-insight-in-the-backgroundubuntu)
* [Start Insight at Ubuntu boot](https://github.com/Nathan-LS/Insight/wiki/Running-Insight-in-the-background(Ubuntu)#start-insight-on-startup-ubuntu)
