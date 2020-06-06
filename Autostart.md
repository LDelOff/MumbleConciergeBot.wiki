Добавим бота в автозагрузку

Взято [отсюда](https://github.com/azlux/botamusique/wiki/Run-botamusique-as-a-daemon-In-the-background)

1. В папке /etc/systemd/system/ создаём  mumbleconciergebot.service (название можно и покороче)
2. Прописываем

> [Unit]

> Description=haron

> [Service]

> ExecStart=/root/MumbleConciergeBot/venv/bin/python3 /root/MumbleConciergeBot/start_bot.py

> Restart=always

> Type=simple

> RestartSec=15s

> WorkingDirectory=/root/MumbleConciergeBot

> [Install]

> WantedBy=multi-user.target

3. Сохраняем и запускаем 

`systemctl daemon-reload`

`systemctl start mumbleconciergebot.service`