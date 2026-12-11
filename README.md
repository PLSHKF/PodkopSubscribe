# PodkopSubscribe

Надстройка LuCI для импорта подписок VLESS в Podkop, настройки HWID и просмотра серверов URLTest.

## Установка

Подключитесь к роутеру по SSH и выполните:

```sh
curl -fLsS https://github.com/PLSHKF/PodkopSubscribe/releases/latest/download/install.sh -o /tmp/podkop-subscribe-install.sh && sh /tmp/podkop-subscribe-install.sh
```

Команда скачивает `install.sh` из последнего стабильного релиза GitHub. При выпуске новой версии публикуйте `install.sh` вместе с обоими пакетами под прежним именем. Установщик выбирает `opkg` или `apk` и проверяет SHA-256 пакета. Требуются OpenWrt, установленный Podkop, `curl` и доступ к GitHub. Ветка `opkg` проверена на Cudy с OpenWrt 24.10, ветка `apk` — в изолированной среде OpenWrt 25.12.6.

После установки откройте «Службы → Подписка Podkop» в LuCI.
