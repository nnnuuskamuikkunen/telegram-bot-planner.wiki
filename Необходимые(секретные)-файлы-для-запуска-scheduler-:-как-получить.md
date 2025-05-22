Чтобы работал код в scheduler.py, нужно получить файл credentials.json

Для этого нужно:

1. Создать свой проект в Google-cloud и активировать Google Calendar API. Подробные инструкции по созданию проекта [созданию проекта](https://developers.google.com/workspace/guides/create-project?hl=ru) и [активации](https://developers.google.com/workspace/calendar/api/quickstart/python?hl=ru)

2. В разделе "APIs and Sevices" перейти в "Credentials"
![](https://github.com/nnnuuskamuikkunen/telegram-bot-planner/blob/google-calendar/getting_credentials-1.jpg)

Нажать "Create credentials", "Create OAuth client ID", далее выбрать из "Application type" -- desktop app, затем "Create"

![](https://github.com/nnnuuskamuikkunen/telegram-bot-planner/blob/google-calendar/getting_credentials-2.jpg)


В появившемся окне скачать файл JSON(Download JSON)

![](https://github.com/nnnuuskamuikkunen/telegram-bot-planner/blob/google-calendar/getting_credentials-3.jpg)

Скачанный файл переименовать "credentials.json" и положить в ту же папку, что и код scheduler.py

P.S. Для того, чтобы запустить бота, не забудьте также получить токен вашего бота у [Bot Father](https://telegram.me/BotFather) и вставить его в файл config.py