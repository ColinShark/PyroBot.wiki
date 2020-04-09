# Setup

Though the setup should be relatively straightforward, some might still run into complications.
This Wiki page aims to resolve those issues completely.

----

PyroBot is a Telegram Userbot that relies on several dependencies that are always kept up-to-date in the
[`requirements`](https://github.com/ColinTheShark/PyroBot/blob/master/requirements.txt) file.

While using a Virtual Environment is optional, it is highly recommended to use one to not have PyroBots dependencies potentially interfere with other programs installed on your machine. You can leave out Steps 3 and 4 if you like.

0. Get [API Credentials from Telegram](https://my.telegram.org?to=apps). Save these for later.
1. Clone the repository (duh) `git clone https://github.com/ColinTheShark/PyroBot`
2. Enter the PyroBot directory `cd PyroBot`
3. Set up a Virtual Environment `python -m venv venv`
4. Activate the new VEnv `source venv/bin/activate`
5. Install all requirements `python -m pip install -r requirements.txt`
6. Copy or Rename the [Sample Config](https://github.com/ColinTheShark/PyroBot/blob/master/pyrobot.ini.sample) `mv pyrobot.ini.sample pyrobot.ini`
7. Edit the API Credentials from 0. into the Config file. `nano pyrobot.ini`
8. Start PyroBot `python -m pyrobot`
