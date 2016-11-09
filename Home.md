### Welcome to the AcePHProxy wiki!
Софт предназначен для трансляции Torrent-TV на любое устройство, умеющее проигрывать видео по протоколу HTTP.


### Features
* Воспроизведение torrent-tv потоков с сайта torrent-tv.ru (требуется подписка, 2р в день)
* Воспроизведение .torrent-файлов с поддержкой перемотки и запуска "не с начала"
* Представление .torrent-файла из нескольких видео (сезон сериала полностью) как плейлиста с возможностью запуска любой отдельной серии
* Поддержка неограниченного числа клиентов на одну трансляцию (RAM 15Мб на трансляцию)
* Число одновременно транслируемых ТВ-каналов или .torrent-файлов ограничено только свободной памятью
* приятный консольный ncurses-UI
* XBMC-related: уведомления клиента при ошибках запуска, пропадании инета, проблемах с ace-сервером, набор workarounds для повышения качества работы XBMC с AcePHProxy
* поддержка различных интерфейсов (ncurses, websocket, text), возможна работа и без UI


### запуск
рекомендуемый способ запуска - в сессии screen. Установка screen - `aptitude install screen`

строка для /etc/rc.local

`sudo -iu <deb_user> LANG=ru_RU.UTF-8 /bin/bash /home/<deb_user>/scripts/AllAceSessionUp &`

сам скрипт AllAceSessionUp:

    #!/bin/sh

    # в первом же окне будет UI AcePHProxy-демона
    screen -dmS ace -t ace sh -c "/usr/bin/php /home/<deb_user>/scripts/AcePHProxy/acePHP.php 2>/home/<deb_user>/scripts/AcePHProxy/ace.log"

    # окно с логами. не получается переименовать окна, кроме первого, через параметр -t
    screen -S ace -X screen 1 tail -f /home/<deb_user>/scripts/AcePHProxy/ace.log /var/log/acestreamengine.log
    # только отдельной командой
    screen -S ace -p1 -X title logs

    OPTIONS="--client-console --live-cache-size 200000000 --upload-limit 500 \
        --max-upload-slots 5 --live-buffer 45 --download-limit 2000"

    # также надо запустить ace server
    screen -S ace -X screen 2 sh -c "/usr/bin/acestreamengine $OPTIONS 2>&1 | tee /var/log/acestreamengine.log"
    # только отдельной командой
    screen -S ace -p2 -X title srv

### Пример плейлиста
см. тут https://github.com/mexxval/AcePHProxy/wiki/Playlist

### Ncurses UI
рекомендуется модуль ncurses для php, устанавливается так

`pecl install ncurses`

для pecl требуется php5-dev и php-pear

