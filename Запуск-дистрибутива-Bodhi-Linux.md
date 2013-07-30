Linux Deploy поддерживает запуск дистрибутива <a href="http://www.bodhilinux.com/">Bodhi Linux</a> под Android.

## Инструкция

**1)** Получить ссылку на <a href="http://sourceforge.net/projects/bodhilinux/files/ARMHF/rootfs/">rootfs архив Bodhi Linux</a>.

**2)** В приложении Linux Deploy создать новый профиль и в параметрах указать следующее: Дистрибутив - RootFS; URL-адрес зеркала - полученная ранее ссылка (например, http://netcologne.dl.sourceforge.net/project/bodhilinux/ARMHF/rootfs/bodhi-rootfs-20130124.tar.gz); Тип установки - Файл; Путь установки - путь к будущему файлу образа (например, /mnt/sdcard/bodhi.img); Имя пользователя - android; Окружение рабочего стола - Другое, Установить GUI - Нет. Выполнить установку (Параметры -> Установить). На данном этапе создается новый образ системы в который распаковывается архив rootfs.

**3**) После завершения установки снова зайти в параметры Linux Deploy и изменить следующее: Дистрибутив - Debian; Версия дистрибутива - wheezy; Архитектура - armhf; Окружение рабочего стола - XTerm; Установить GUI - Да. Остальные параметры менять не нужно. Выполнить переконфигурацию (Параметры -> Переконфигурация). На данном этапе выполняется установка GUI (xorg и VNC сервер).

**4)** Запустить Linux кнопкой СТАРТ из главного окна приложения. Подключиться по VNC, пароль - changeme.

**5)** Через открывшийся по VNC терминал настроить автозапуск окружения рабочего стола:

    cat << EOF > ~/.vnc/xstartup
    XAUTHORITY=\$HOME/.Xauthority
    LANG=ru_RU.UTF-8
    export XAUTHORITY LANG
    echo \$\$ > /tmp/xsession.pid
    enlightenment_start
    EOF
    chmod 755 ~/.vnc/xstartup

И доставить недостающие пакеты:

    sudo apt-get install locales openssh-server -yq

**6)** Перезапустить Linux через интерфейс программы. Подключиться по VNC, пароль - changeme. Должен открыться рабочий стол среды [E17](http://ru.wikipedia.org/wiki/Enlightenment). Также должен работать доступ по SSH, логин - android, пароль - changeme.