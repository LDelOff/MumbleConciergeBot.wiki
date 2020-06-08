Примерный вид:
```
[Server]
address = 127.0.0.1
port = 64738
password = 
tokens =
[Bot]
bot_name = Харон
certfile = haron.pem
data_folder = bot_data
userlist = userlist.ini
admins = admin1;admin2;
[Command user]
help = !help - Вызывает это сообщение
send = !send !"имя пользователя"!"сообщение" - Отправить оффлайн сообщение
users = !users - Cписок лиц, кому можно оставить сообщение
[Command admin]
createfoldertree = !createfoldertree - создает в папке data_folder множество каталогов, соответсвующих своему каналу
deletefoldertree = !deletefoldertree - удаляет эту папку(ОСТОРОЖНО! не потеряйте, всё что сделали)
```

**Секция Server:**

address - адрес сервера

port - порт

password - пароль (если такой имеется)

tokens - токены доступа к каналам(если такие имеются)


**Секция Bot:**

bot_name - имя бота на сервере

certfile - путь до сертификата

data_folder - путь до папки с файлами приветствия

userlist - путь до файла - почтового ящика(в нем список пользователя и сообщения)

admins - ники админов


**Секции Command** содержат тексты сообщений при вызове команды !help.

