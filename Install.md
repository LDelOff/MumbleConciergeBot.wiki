Как установить бота. Инструкция для linux (Armbian ubuntu на Orange PI 3)
1. Устанавливаем Python

`sudo apt-get install python3.6`

2. [Устанавливаем](http://linux-user.ru/distributivy-linux/programmy-dlya-linux/kak-ustanovit-kodek-opus-1-2-v-ubuntu-16-04-14-04/) Opus 

`sudo apt-get install libopus0 opus-tools`

3. [Устанавливаем](https://tecadmin.net/install-ffmpeg-on-linux/) FFmpeg

`sudo add-apt-repository ppa:jonathonf/ffmpeg-4`

`sudo apt-get update`

`sudo apt-get install ffmpeg`

4. Устанавливаем git

'sudo apt-get install git'

5. Качаем бота

`git clone https://github.com/LDelOff/MumbleConciergeBot.git`

6. Подготовим Python для работы с ботом

`cd MumbleConciergeBot/`

`python3 -m venv venv`

`venv/bin/pip install wheel`

`venv/bin/pip install -r requirements.txt`

7. Подготовим файл с настройками (продублируем settings.default..ini) и переименуем в settings.ini

8. Обязательно [генерируем](https://github.com/azlux/botamusique#configuration) сертификат

`openssl req -x509 -nodes -days 3650 -newkey rsa:2048 -keyout haron.pem -out haron.pem -subj "/CN=haron"` 

9. Запускаем бота

`python3 start_bot.py`


