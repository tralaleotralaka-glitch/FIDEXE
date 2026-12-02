# Android UI check — CI report

Собрано автоматически: эмулятор Android, настоящий APK, мок-ноутбук.

- время (UTC): 2026-12-02 19:29
- коммит: c315fcaa75aadad409ecd578d91796266a194353
- итог: есть провалы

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
- кадров камеры получено: 15
- команда блокировки дошла до ноутбука
- интернет-канал перед отключением Wi-Fi: 4 строк лога
- ноутбук жив и работает (127.0.0.1:47812 отвечает)
- старый адрес ноутбука 47811 больше не отвечает — телефон в другой сети
- screenshot: relay.png
- команд, пришедших по локальному адресу: []
- FAIL: the command reached the laptop over the local network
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
