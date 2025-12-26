### Шаг 1: Подготовка MikroTik (RouterOS v7)

В 7-й версии RouterOS REST API обычно включен по умолчанию, но нужно проверить и минимально обезопасить.

1.  Включите сервис `www-ssl` (или `www`):
    REST API работает через веб-сервер роутера.
    *   Зайдите в WinBox: IP -> Services.
    *   Убедитесь, что сервис www-ssl (порт 443) включен. Использование ssl предпочтительнее, так как пароли передаются в открытом виде при обычном HTTP.

2.  Создайте пользователя (опционально, но рекомендуется):
    Вместо использования главного админа (admin), лучше создать пользователя с правами только на API или минимальными правами.
    *   System -> Users.
    *   Создайте группу api_group с правами read, write, test, api, rest-api (в v7 есть отдельная галочка rest-api).
    *   Создайте пользователя (например, wol_bot) и добавьте его в эту группу.

### Шаг 2: Формирование запроса cURL

Команда curl уже встроена в Windows 10/11. Синтаксис REST API в RouterOS v7 прост: эндпоинты повторяют структуру меню командной строки.  
Остаетс создать файл с расширение .bat и вставить код, подставив свои значения

    @echo off
    setlocal enabledelayedexpansion

    REM Настройки MikroTik
    set ROUTER_IP=192.168.81.1
    set USERNAME=wol_bot
    set PASSWORD=password
    set MAC_ADDRESS=00:00:00:00:00:00
    set interface=ether5-LAN-PROX
    echo Отправка WoL запроса через MikroTik...
    REM Отправляем WoL через MikroTik API
    curl -k -u %USERNAME%:%PASSWORD% "http://%ROUTER_IP%/rest/tool/wol" ^
    -H "content-type: application/json" ^
    -d "{\"mac\":\"%MAC_ADDRESS%\",\"interface\":\"%interface%\"}" ^
    --anyauth
    if %errorlevel% equ 0 (
    echo WoL запрос успешно отправлен!
    ) else (
    echo Ошибка при отправке WoL запроса
    pause
    )
