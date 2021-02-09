### Установка необходимых пакетов

```
sudo yum install -y mesa-libGL mesa-libGLU gdm xorg-x11-server-Xorg xclock xorg-x11-utils glx-utils
```

### Синхронизация сокета X11

Нужно остановить контейнер и в конфигурационный файл добавить следующую строку, для синхронизации сокета X11 хостовой и гостевой систем:
```
lxc.mount.entry = /tmp/.X11-unix tmp/.X11-unix none bind,optional,create=dir,ro
```
Далее необходимо определить значение переменной окружения DISPLAY в хостовой системе:
```
echo $DISPLAY
:0
```
Теперь можно запустить контейнер, авторизоваться, создать аналогичную переменную окружения в гостевой системе и проверить, что синхронизация сокета работает.
```
[cad@centos7 ~]$ export DISPLAY=:0
[cad@centos7 ~]$ xclock
```
Чтобы каждый раз не задавать переменную окружения вручную, можно добавить export DISPLAY=:0 в файл ~/.bash_profile

### Настройка контейнера для использования графического ускорения

#### Intel GPU

Достаточно добавить в конфигурацию контейнера проброс директории /dev/dri и разрешить работу с символьными устройствами, ассоциированными с графическим адаптером. Для этого нужно выполнить следующую команду:
```
ls -l /dev/dri
total 0
drwxr-xr-x   2 root root         80 фев  9 14:58 by-path
crw-rw----+  1 root video  226,   0 фев  9 14:58 card0
crw-rw----+  1 root render 226, 128 фев  9 14:58 renderD128
```
Здесь видно, что есть два символьных устройства (первый символ в выводе ls - c, т.е. char): /dev/dri/video и /dev/dri/render, мажорный номер этих устройств - 226. В конфигурационный файл нужно добавить следующие строки:
```
lxc.cgroup.devices.allow = c 226:* rwm
lxc.mount.entry = /dev/dri dev/dri none bind,optional,create=dir
```
После запуска контейнера для проверки можно запустить glxgears, при этом не должно возникать ошибок.

#### Nvidia GPU



1) Для этого необходимо узнать версию драйвера NVIDIA, установленного на хосте при помощи команды nvidia-smi

{code::title=Commands|borderStyle=solid}
Tue Dec 10 17:45:34 2019
+-----------------------------------------------------------------------------+
| NVIDIA-SMI 435.21       Driver Version: 435.21       CUDA Version: 10.1     |
|-------------------------------+----------------------+----------------------+
| GPU  Name        Persistence-M| Bus-Id        Disp.A | Volatile Uncorr. ECC |
| Fan  Temp  Perf  Pwr:Usage/Cap|         Memory-Usage | GPU-Util  Compute M. |
|===============================+======================+======================|
|   0  GeForce GTX 105...  Off  | 00000000:01:00.0  On |                  N/A |
|  0%   41C    P0    N/A /  95W |    232MiB /  4038MiB |      0%      Default |
+-------------------------------+----------------------+----------------------+

+-----------------------------------------------------------------------------+
| Processes:                                                       GPU Memory |
|  GPU       PID   Type   Process name                             Usage      |
|=============================================================================|
|    0      2156      G   /usr/lib/xorg/Xorg                           229MiB |
+-----------------------------------------------------------------------------+
{code}

В данном случае версия драйвера 435.21. Необходимо скачать драйвер с такой же версией с сайта NVIDIA

2) Определяем номера драйверов, ассоциированных с графическими устройствами в хостовой системе - это 195, 234 и 226

{code::title=Commands|borderStyle=solid}
ls -al /dev/dri
total 0
drwxr-xr-x   3 root root       100 дек 10 11:15 .
drwxr-xr-x  21 root root      4780 дек 10 14:16 ..
drwxr-xr-x   2 root root        80 дек 10 11:15 by-path
crw-rw----+  1 root video 226,   0 дек 10 11:15 card0
crw-rw----+  1 root video 226, 128 дек 10 11:15 renderD128

ls -al /dev | grep nvidia
crw-rw-rw-   1 root root    195,   0 дек 10 11:15 nvidia0
crw-rw-rw-   1 root root    195, 255 дек 10 11:15 nvidiactl
crw-rw-rw-   1 root root    195, 254 дек 10 11:15 nvidia-modeset
crw-rw-rw-   1 root root    234,   0 дек 10 11:15 nvidia-uvm
crw-rw-rw-   1 root root    234,   1 дек 10 11:15 nvidia-uvm-tools
{code}

В конфигурационный файл добавляем строки, которые пробрасывают графические устройства и разрешают работу с ними:

{code::title=Commands|borderStyle=solid}
lxc.cgroup.devices.allow = c 195:* rwm
lxc.cgroup.devices.allow = c 226:* rwm
lxc.cgroup.devices.allow = c 234:* rwm
lxc.mount.entry = /dev/dri dev/dri none bind,optional,create=dir
lxc.mount.entry = /dev/nvidia0 dev/nvidia0 none bind,create=file
lxc.mount.entry = /dev/nvidiactl dev/nvidiactl none bind,create=file
lxc.mount.entry = /dev/nvidia-modeset dev/nvidia-modeset none bind,create=file
lxc.mount.entry = /dev/nvidia-uvm dev/nvidia-uvm none bind,create=file
{code}

Запускаем контейнер, консоль контейнера и производим установку драйверов, при установке драйверов указывается ключ \--no-kernel-module, так как модули ядра уже установлены. В процессе установки нужно соглашаться на все предложенные пункты. После установки драйверов можно запустить nvidia-smi и glxgears для проверки.

{code::title=Commands|borderStyle=solid}
sudo lxc-start centos7
sudo lxc-console centos7
[cad@centos7 ~]$ sudo NVIDIA-Linux-x86_64-435.21.run --no-kernel-module
[cad@centos7 ~]$ nvidia-smi
[cad@centos7 ~]$ glxgears
{code}

Установщик драйвер желательно скопировать в контейнер и не удалять после установки, т.к. если на хосте обновится драйвер, то в контейнере нужжно будет удалить старый при помощи имеющегося установщика и установить новый.