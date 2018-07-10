# Running Insight in the background(Ubuntu)
This guide assumes you followed the installation guide found [here](https://github.com/Nathan-LS/Insight/wiki/Installation).

Ensure you have **screen**:
```
sudo apt-get update
sudo apt-get install screen
```
Assuming the paths from the installation guide we will create a new executable file to make the virtual environment run Insight in a screen session named **insight**. The code will navigate to Insight's project directory, pull any updates from Git, and then start the bot.
```
nano insight_start.sh
```
Paste the following code
```
cd ~/InsightProjectFiles/Insight
git pull
screen -dmS insight InsightEnv/bin/python3 main.py -api
```
Save this file by typing **'CRTL-X'**, **'Y'**, **'ENTER'**.

Allow the file to have execute permissions:
```
chmod +x insight_start.sh
```

Running this file
```
~/InsightProjectFiles/Insight/insight_start.sh
```
Will start insight in a screen session accessible by running:
```
screen -r insight
```

You can use the keyboard shortcut **CRTL-A-D** to minimize the screen session into the background. To terminate Insight, run:
```
screen -S insight -X quit
```


# Start Insight on startup (Ubuntu)
Assuming you followed the [guide to create a start script](#running-insight-in-the-backgroundubuntu), begin editing the crontab:
```
crontab -e
```

Add the following entry at the end of the file:
```
@reboot ~/InsightProjectFiles/Insight/insight_start.sh
```

Save this file by typing **'CRTL-X'**, **'Y'**, **'ENTER'** if you are using **nano**. Now when Ubuntu starts the Insight startup script will be called, creating a screen session named **insight**.
 


