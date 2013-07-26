Дистрибутив <a href="http://www.raspbian.org/RaspbianMate">Raspbian MATE</a> основан на Debian и разрабатывается для Raspberry Pi, в качестве окружения рабочего стола используется <a href="http://mate-desktop.org/">MATE</a>. Этот дистрибутив можно запустить под Android через Linux Deploy.

## Инструкция

**1)** Скачать образ с <a href="http://www.raspbian.org/PiscesMATEImages">официального сайта</a>: <a href="http://archive.raspbian.org/images/rpi_pisces_mate_r2.zip">rpi_pisces_mate_r2.zip</a>

**2)** Извлечь из полного образа образ третьего раздела (выполнять из-под Linux):

    kpartx -v -a rpi_pisces_mate_r2.img
    dd if=/dev/mapper/loop0p3 of=/tmp/rpi_pisces_mate.img bs=1M

**3)** Скопировать файл rpi_pisces_mate.img на карту памяти устройства.

**4)** В приложении Linux Deploy создать новый профиль и в параметрах указать дистрибутив - Debian, версия - wheezy, тип установки - файл, путь установки - путь к файлу rpi_pisces_mate.img, имя пользователя - raspbian, окружение рабочего стола - Другое, установить GUI - да. Выполнить переконфигурацию (Параметры -> Переконфигурация).

**5)** Запустить Linux второй кнопкой из главного окна приложения. Подключиться по SSH, логин - raspbian, пароль - changeme

**6)** Настроить автозапуск окружения рабочего стола по VNC:

    cat << EOF > ~/.vnc/xstartup
    XAUTHORITY=\$HOME/.Xauthority
    LANG=ru_RU.UTF-8
    export XAUTHORITY LANG
    echo \$\$ > /tmp/xsession.pid
    mate-session
    EOF
    chmod 755 ~/.vnc/xstartup

**7)** Перезапустить Linux через интерфейс программы. Подключиться по VNC, пароль - changeme