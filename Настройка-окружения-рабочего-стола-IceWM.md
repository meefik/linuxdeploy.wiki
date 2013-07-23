Установка и настройка окружения рабочего стола, которого нет в списке настроек программы Linux Deploy, на примере <a href="http://ru.wikipedia.org/wiki/IceWM">IceWM</a>.

Для этого нужна установленная система, можно без окружения рабочего стола (в данном случае Debian Wheezy). Далее нужно подключиться к системе по SSH и выполнить установку окружения:

    sudo apt-get update
    sudo apt-get install tightvncserver x11-xserver-utils xfonts-base \
                         icewm xterm menu shared-mime-info \
                         --no-install-recommends -yq
    sudo apt-get clean

После этого нужно настроить автозапуск:

    mkdir ~/.vnc
    chmod 755 ~/.vnc
    echo "MPTcXfgXGiY=" | base64 -d > ~/.vnc/passwd
    chmod 600 ~/.vnc/passwd
    cat << EOF > ~/.vnc/xstartup
    XAUTHORITY=\$HOME/.Xauthority
    LANG=ru_RU.UTF-8
    export XAUTHORITY LANG
    echo \$\$ > /tmp/xsession.pid
    icewm-session
    EOF
    chmod 755 ~/.vnc/xstartup

После этих опрерация будет установлены VNC сервер и IceWM, а также настроен автозапуск при старте VNC. Пароль к VNC будет: changeme