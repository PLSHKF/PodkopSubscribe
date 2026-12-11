# PodkopSubscribe

Надстройка LuCI для импорта подписок VLESS в Podkop, настройки HWID и просмотра серверов URLTest.

## Установка

Подключитесь к роутеру по SSH и выполните:

```sh
opkg install https://github.com/PLSHKF/PodkopSubscribe/releases/download/v1.0.0/luci-app-podkop-subscription_1.0.0-1_all.ipk
```

Пакет проверен на OpenWrt 24.10 с Podkop 0.7.22. Для установки нужны `opkg`, установленный Podkop и доступ роутера к GitHub. После установки откройте «Службы → Подписка Podkop» в LuCI.
