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
Директорию для установки Allegro нужно указать /opt/cad/spb/SPB174, для InstallShield - /opt/cad/spb. Далее будет запущен InstallShield, в нем нужно указать путь /opt/cad/spb/SPB174 для установки ПО

### Переменные окружения
После установки необходимо создать следующие переменные окружения:
```
export PATH=$PATH:/opt/cad/spb/SPB174/tools/bin
export CDS_LIC_FILE=5280@localhos
```
Для того чтобы не создавать их заново каждый раз после перезагрузки, можно добавить переменные окружения в ~/.bash_profile:
```
PATH=$PATH:/opt/cad/spb/SPB174/tools/bin

export PATH
export DISPLAY=:0.0
export CDS_LIC_FILE=5280@localhost
```
### Проверка конфигурации

Выполняется при помощи утилиты checkSysConf, которая устанавливается вместе с Allegro
```
[cad@centos7 ~]$ checkSysConf SPB17.2
```
Все пункты в Validating PACKAGE requirements должны быть PASS, кроме CURL, который может быть FAIL, но это некритично.

### Запуск

Сначала нужно запустить сервер лицензии:
```
lmgrd -c /path/to/license/file
```
После этого можно запускать нужный инструментарий
1) allegro - редактор PCB
2) syscap  - схемный редактор