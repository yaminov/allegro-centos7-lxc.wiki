### Установка необходимых пакетов
```
[cad@centos7 ~]$ sudo yum -y install glibc elfutils-libelf ksh csh curl glibc-devel shadow-utils util-linux motif libXScrnSaver libXext-devel xdpyinfo
[cad@centos7 ~]$ sudo yum -y install glibc.i686 redhat-lsb.i686 libXext.i686 libXtst.i686
[cad@centos7 ~]$ sudo yum -y groupinstall java
```
### Подготовка директории для установки
```
[cad@centos7 ~]$ sudo chmod 777 /opt
[cad@centos7 ~]$ mkdir /opt/cad
[cad@centos7 ~]$ mkdir /opt/cad/spb
```
### Установка
Предварительно нужно распаковать архив в директорию хостовой системы, которая доступна из гостевой, в данном случае это /opt/distr. Далее можно запускать инсталлятор: 
```
[cad@centos7 ~]$ /mnt/opt/distr/spb17.4/base/CDROM1/SETUP.SH
```
Директорию для установки Allegro нужно указать /opt/cad/spb/SPB174, для InstallShield - /opt/cad/spb. Далее будет запущен InstallShield в нем нужно указать путь /opt/cad/spb/SPB174 для установки ПО

### Переменные окружения