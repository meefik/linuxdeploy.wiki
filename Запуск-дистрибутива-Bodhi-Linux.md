Linux Deploy поддерживает запуск дистрибутива <a href="http://www.bodhilinux.com/">Bodhi Linux</a> под Android.

## Инструкция

**1)** Скачать <a href="http://www.bodhilinux.com/downloads_mobile.php">образ Bodhi Linux</a> (RaspBerry Pi).

**2)** Извлечь из полного образа образ второго раздела (выполнять из-под Linux):

    kpartx -v -a bodhi-pi-20121127.img
    dd if=/dev/mapper/loop0p2 of=/tmp/bodhi.img bs=1M

Готовый образ раздела можно скачать <a href="https://dl.dropbox.com/u/23375191/bodhi.7z">здесь</a>.

**3)** Скопировать файл bodhi.img на карту памяти устройства.

**4)** В приложении Linux Deploy создать новый профиль и в параметрах указать дистрибутив - Debian, версия - wheezy, тип установки - файл, путь установки - путь к файлу bodhi.img, имя пользователя - pi, окружение рабочего стола - Другое, установить GUI - да. Выполнить переконфигурацию (Параметры -> Переконфигурация).

**5)** Запустить Linux второй кнопкой из главного окна приложения. Подключиться по SSH, логин - pi, пароль - changeme

**6)** Настроить автозапуск окружения рабочего стола по VNC:

    cat << EOF > ~/.vnc/xstartup
    XAUTHORITY=\$HOME/.Xauthority
    LANG=ru_RU.UTF-8
    export XAUTHORITY LANG
    echo \$\$ > /tmp/xsession.pid
    enlightenment_start
    EOF
    chmod 755 ~/.vnc/xstartup

**7)** Перезапустить Linux через интерфейс программы. Подключиться по VNC, пароль - changeme