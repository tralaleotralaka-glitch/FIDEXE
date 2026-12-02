# Android UI check — CI report

Собрано автоматически: эмулятор Android, настоящий APK, мок-ноутбук.

- время (UTC): 2026-12-02 19:35
- коммит: db24dd8b5a10730ea78fe0d8be47e6699127615d
- итог: всё зелёное

- screenshot: connect.png
- screenshot: filled.png
- screenshot: control.png
- телефон остался подключён после перезапуска приложения
- screenshot: remember.png
- пульт жив после «Найти заново»
- screenshot: apps.png
- screenshot: apps-closed.png
- screenshot: camera.png
- screenshot: locked.png
- вход по коду принят API ноутбука
- программа закрыта с телефона
- кадров камеры получено: 14
- команда блокировки дошла до ноутбука
- интернет-канал перед отключением Wi-Fi: 4 строк лога
- ноутбук жив и работает (127.0.0.1:47812 отвечает)
- старый адрес ноутбука 47811 больше не отвечает — телефон в другой сети
- screenshot: relay.png
- команд, пришедших по локальному адресу: 0
- по локальному адресу команда не приходила — значит, точно через интернет
- блокировка через интернет (публичный брокер, E2E-шифрование) — дошла
- пульт сам переключился на интернет-канал
- пульт показывает готовый интернет-канал
- на экране: text='Интернет-канал: готов (broker.hivemq.com:8883)'

## Скриншоты в папке

- CI-STATUS.md
- app-relay-before.txt
- app-relay.txt
- apps-closed.png
- apps.png
- camera.png
- connect.png
- control.png
- far-state.json
- filled.png
- locked.png
- mock-far.txt
- relay-host.txt
- relay.png
- remember.png
- ui-relaunch.txt
- ui-relay.txt
