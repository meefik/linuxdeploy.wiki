Через Linux Deploy под Android можно запустить дистрибутив <a href="http://ru.wikipedia.org/wiki/%C3%85ngstr%C3%B6m">Angstrom</a>.

## Инструкция

**1)** Создать образ системы (rootfs) в формате tar.gz на сайте [narcissus.angstrom-distribution.org](http://narcissus.angstrom-distribution.org/) и скопировать на карту памяти устройства.

**2)** В приложении Linux Deploy создать новый профиль и в параметрах указать тип установки - файл, путь установки - путь к будущему образу (например, /mnt/sdcard/angstrom.img), размер образа - 100 (можно больше), имя пользователя - android, окружение рабочего стола - XTerm. Остальные параметры менять не нужно, новую установку или переконфигурацию запускать тоже не нужно.

**3)** Подготовить образ и распаковать в него rootfs. Для этого достаточно выполнить из консоли Android (можно использовать ConnectBot, либо любой другой терминал):

    linuxdeploy prepare
    linuxdeploy mount
    tar xzpf /mnt/sdcard/angstrom.tar.gz -O /data/local/linux/mnt

Здесь /mnt/sdcard/angstrom.tar.gz путь к архиву rootfs, а /data/local/linux - директория рабочего окружения Linux Deploy.

**4)** Выполнить базовую конфигурацию и установить необходимые пакеты. Для этого из консоли Android выполнить:

    linuxdeploy generic
    linuxdeploy shell "opkg update"
    linuxdeploy shell "opkg install initscripts sysvinit sysvinit-pidof shadow bash \
        localedef glibc-localedata-en-us glibc-localedata-ru-ru tzdata dropbear sudo \
        xserver-xorg-xvfb x11vnc xinit xterm"

**5)** Запустить SSH сервер:

    linuxdeploy shell "/etc/init.d/dropbear start"

Теперь можно подключиться по SSH, логин - android, пароль - changeme, порт 22. Остановить SSH сервер:

    linuxdeploy shell "/etc/init.d/dropbear stop"

**6)** Запустить VNC сервер:

    linuxdeploy shell
    xinit /bin/su - android -c 'export DISPLAY=:0; ~/.vnc/xstartup' -- /usr/bin/Xvfb :0 -screen 0 800x400x16 -nolisten tcp -ac &
    su - android -c 'x11vnc -forever -display :0 -wait 10' &

Теперь можно подключиться по VNC, пароль - changeme, порт 5900. Остановить VNC сервер:

    pkill -9 Xvfb

**7)** Настройка автоматического запуска/остановки SSH и VNC через Android-интерфейс Linux Deploy (кнопками СТАРТ/СТОП). Настройка SSH:

    linuxdeploy shell "ln -s /etc/init.d/dropbear /etc/init.d/ssh"

Настройка VNC:

    linuxdeploy shell
    cat << EOF > /usr/bin/vncserver
    #!/bin/sh
    [ $# -eq 0 ] && exit 1
    VNC_DISPLAY=$1
    shift
    while true; do
       case $1 in
       -depth)
          VNC_DEPTH=$2; shift 2; continue
       ;;
       -geometry)
          VNC_GEOMETRY=$2; shift 2; continue
       ;;
       -dpi)
          VNC_DPI=$2; shift 2; continue
       ;;
       *)
          break
       ;;
       esac
    done
    if [ -n "$VNC_DEPTH" -a -n "$VNC_GEOMETRY" -a -n "$VNC_DPI" ]; then
       Xvfb ${VNC_DISPLAY} -screen 0 ${VNC_GEOMETRY}x${VNC_DEPTH} -dpi ${VNC_DPI} -nolisten tcp -ac &
       x11vnc -forever -display ${VNC_DISPLAY} -wait 10 &
       sleep 1
       DISPLAY=${VNC_DISPLAY} ~/.vnc/xstartup &
    else
       pkill -9 Xvfb
    fi
    exit 0
    EOF
    chmod 755 /usr/bin/vncserver