# PodkopSubscribe

Надстройка LuCI для импорта подписок VLESS в Podkop, настройки HWID и просмотра серверов URLTest.

## Установка

Подключитесь к роутеру по SSH и выполните:

```sh
curl -fLsS https://github.com/PLSHKF/PodkopSubscribe/releases/download/v1.0.1/install.sh -o /tmp/podkop-subscribe-install.sh && sh /tmp/podkop-subscribe-install.sh
```

Установщик выбирает `opkg` или `apk` и проверяет SHA-256 пакета. Требуются OpenWrt, установленный Podkop, `curl` и доступ к GitHub. Ветка `opkg` проверена на Cudy с OpenWrt 24.10, ветка `apk` — в изолированной среде OpenWrt 25.12.6.

После установки откройте «Службы → Подписка Podkop» в LuCI.
