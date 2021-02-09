Перед завершением работы хостовой системы необходимо правильным образом освобождать loopback-устройство, иначе система не сможет отмонтировать раздел, на котором лежит файл образа:
```
sudo lxc-stop centos7
sudo vgchange --activate n lxc
sudo losetup -d /dev/loop11
```
А каждый раз после загрузки системы примонтировать образ обратно:
```
sudo losetup /dev/loop11 allegro.img
```
Чтобы не приходилось это делать каждый раз вручную, можно создать systemd-юнит для автоматизации процесса. Для этого необходимо создать файл /etc/systemd/system/lxc-backend.service со следующим содержимым:
{code::title=Commands|borderStyle=solid}
[Unit]
Description=LVM backend for LXC storage

DefaultDependencies=no

Conflicts=umount.target

Requires=opt.mount
Before=local-fs.target umount.target
After=opt.mount

[Service]
ExecStart=/sbin/losetup /dev/loop11 /opt/images/allegro.img
ExecStop=/sbin/vgchange -an lxc
ExecStop=/sbin/losetup -d /dev/loop11

RemainAfterExit=true
Type=oneshot

[Install]
WantedBy=local-fs-pre.target
{code}

В данном случае образ allegro.img лежит на отдельном разделе /opt. Поэтому перед монтированием образа в loopback-устройство необходимо дождаться монтирования /opt в соответствующую директорию файловой системы. Вполне вероятно, что на другой машине с другой конфигурацией устройств и проч. systemd-юнит должен быть изменен соответствующим образом. Далее необходимо разрешить запуск юнита systemd:
```
sudo systemctl enable /etc/systemd/system/lxc-backend.service
```
После перезагрузки можно проверить, что 1) образ смонтирован в loopback 2) LVM видит логический раздел 3) LXC-контейнер стартует. Также можно убедиться, что юнит обрабатывается при завершении работы/загрузки при помощи команды journalctl:
```
journalctl -u lxc-backend

.....
-- Reboot --
дек 10 10:15:15 y214 systemd[1]: Starting LVM backend for LXC storage...
дек 10 10:15:15 y214 systemd[1]: Started LVM backend for LXC storage.
дек 10 11:14:07 y214 systemd[1]: Stopping LVM backend for LXC storage...
дек 10 11:14:07 y214 vgchange[16372]:   0 logical volume(s) in volume group "lxc" now active
дек 10 11:14:07 y214 systemd[1]: Stopped LVM backend for LXC storage.
-- Reboot --
дек 10 11:15:04 y214 systemd[1]: Starting LVM backend for LXC storage...
дек 10 11:15:04 y214 systemd[1]: Started LVM backend for LXC storage.
```