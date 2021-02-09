По умолчанию, все контейнеры связаны с внешним миром через мост, настройки которого хранятся в /etc/default/lxc-net.
В конфигурации контейнера есть строки, отвечающие за настройку сетевого соединения:
```
#lxc.net.0.type = empty
lxc.net.0.type = veth
lxc.net.0.link = lxcbr0
lxc.net.0.flags = up
lxc.net.0.hwaddr = 00:16:3e:c2:00:08
```
Для того, чтобы отключить сеть контейнера, необходимо тип сетевого адаптера задать как empty и закомментировать остальные строки:
```
lxc.net.0.type = empty
#lxc.net.0.type = veth
#lxc.net.0.link = lxcbr0
#lxc.net.0.flags = up
#lxc.net.0.hwaddr = 00:16:3e:c2:00:08
```
