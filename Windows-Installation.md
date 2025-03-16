## Requirements
* [Python 3.11](https://www.python.org/downloads/release/python-3119/)
* [Github](https://gitforwindows.org/)

## Installation (Windows)
If `python` from my instructions does not work, try `py` for the commands.

1. Open Windows Powershell and create the new directory.
```
mkdir c:/ascension; cd c:/ascension
```
2. Clone the repository and install the requirements.
```
git clone https://github.com/dkoz/ascension-bot; cd ascension-bot
python -m pip install setuptools
python -m pip install -r requirements.txt
```
3. Configure the env variables with your bots information.
```
copy .env.example .env
notepad .env

copy config.json.example config.json
notepad config.json
```
4. Start the bot
```
python main.py
```