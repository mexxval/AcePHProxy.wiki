активные UI перечисляются в json-конфиг-файле res/.acePHProxy.settings в секции "ui"

доступные варианты: text, ncurses, websocket

text и ncurses нельзя использовать вместе


### Ncurses UI
консольный интерфейс.
для работы требуется модуль ncurses для php, устанавливается так

`pecl install ncurses`

для pecl требуется php5-dev и php-pear.
скриншот устарел, но для демонстрации UI подходит
[![ncurses](https://github.com/mexxval/AcePHProxy/blob/master/doc/screenshot/b7a71c45e9.jpg?raw=true)](https://github.com/mexxval/AcePHProxy/blob/master/doc/screenshot/b7a71c45e9.jpg?raw=true)

### WebSocket UI
после активации доступен по ссылке http://proxyip:port/websrv/css3dui.html
[![css3d UI](https://github.com/mexxval/AcePHProxy/blob/master/doc/screenshot/css3d_scr5.jpg?raw=true)](https://github.com/mexxval/AcePHProxy/blob/master/doc/screenshot/css3d_scr5.jpg?raw=true)

