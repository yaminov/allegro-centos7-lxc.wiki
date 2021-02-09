### Установка ОС в контейнер

Установка OC Centos 7 производится при помощи следующей команды:
```
sudo lxc-create -n centos7 -t download -B lvm -- d centos -r 7 -a amd64
```
Данная команда создаст контейнер с именем centos7, в который будет установлена ОС CentOS 7 x86_64. в качестве бэкенда для файлового хранилища используется LVM. Если имя созданной виртуальной группы отличается от lxc, то необходимо его явно задать при помощи ключа \--vgname. LXC создаст в виртуальной группе логический раздел, имя которого будет совпадать с именем контейнера. Для того чтобы посмотреть список созданных логических разделов используется команда lvs:
```
sudo lvs
  LV      VG  Attr       LSize Pool Origin Data%  Meta%  Move Log Cpy%Sync Convert
  centos7 lxc -wi-a----- 1,00g
```
Также можно посмотреть список установленных контейнеров:
```
sudo lxc-ls -f
  NAME    STATE    AUTOSTART GROUPS IPV4 IPV6 UNPRIVILEGED
  centos7 STOPPPED 0         -      -    -    false
```
Управление контейнером осуществляется при помощи следующих команд:
```
sudo lxc-start centos7 # запуск контейнера
sudo lxc-stop centos7 # остановка контейнера
sudo lxc-attach centos7 # сессия суперпользователя
sudo lxc-console centos7 # терминал контейнера
```

### Расширение логического раздела

Из вывода команды lvs видно, что размер логического раздела равен 1ГБ, что недостаточно для установки всех необходимых приложений, поэтому нужно расширить логический раздел до размера образа:
```
sudo lvextend -l +100%FREE /dev/lxc/centos7
sudo e2fsck -f /dev/lxc/centos7
sudo resize2fs /dev/lxc/centos7
```
При помощи команды lvs можно убедиться, что логический раздел centos7 увеличился до размера образа. Также можно запустить контейнер и в его консоли посмотреть размер дискового пространства:
```
sudo lxc-start centos7
sudo lxc-attach centos7

bash-4.2# df -h /
Filesystem        Size  Used Avail Use% Mounted on
/dev/lxc/centos7   25G  487M   23G   3% /
```
### Добавление пользователя

Далее необходимо установить минимальный набор пакетов, создать пользователя cad и добавить его в группу wheel (аналог sudoers в ubuntu):
```
bash-4.2# yum install -y sudo mc nano bash-completion bash-completion-extras
bash-4.2# adduser cad
bash-4.2# passwd cad
bash-4.2# usermod -a -G wheel cad
bash-4.2# exit
```
После этого можно запустить консоль и авторизоваться под пользователем cad:
```
sudo lxc-console centos7

CentOS Linux 7 (Core)
Kernel 5.4.0-65-generic on an x86_64

centos7 login:
```
Escape-комбинация для возвращения управления в терминал хостовой ОС: _CTRL a + q_

### Заключительный этап предварительной настройки контейнера

Необходимо остановить контейнер и открыть конфигурационный файл для правки:
```
sudo lxc-stop centos7
sudo nano /var/lib/lxc/centos7/config
```
Во-первых, в конфигурацию можно добавить строки, которые снимают некоторые ограничения с контейнера:
```
lxc.apparmor.profile = unconfined
lxc.cap.drop =
lxc.cgroup.devices.allow = a
```
Во-вторых, можно организовать проброс хостовой директрии в контейнер:
```
lxc.mount.entry = /opt mnt/opt none bind,create=dir 0 0
```
После загрузки контейнера, в /mnt/opt будет отображаться /opt хостовой системы