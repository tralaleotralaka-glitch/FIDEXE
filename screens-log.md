# emulator UI test log

devices: List of devices attached emulator-5554	offline  

## gradle
Note: Some input files use or override a deprecated API.
Note: Recompile with -Xlint:deprecation for details.

## mock desktop
[mock] FIDEXE desktop API on 0.0.0.0:47811 (demo@fidexe.app / demo-pass-123, code 370904)
[mock] "GET /api/info HTTP/1.1" 200 -
[mock] "GET /api/demo/code HTTP/1.1" 200 -
[mock] phone paired with code: unknown Android SDK built for x86_64
[mock] "POST /api/pair HTTP/1.1" 200 -
[mock] "GET /api/status HTTP/1.1" 200 -
[mock] "GET /api/status HTTP/1.1" 200 -
[mock] "GET /api/status HTTP/1.1" 200 -
[mock] "GET /api/status HTTP/1.1" 200 -
[mock] "GET /api/status HTTP/1.1" 200 -
[mock] "GET /api/status HTTP/1.1" 200 -
[mock] "GET /api/status HTTP/1.1" 200 -
[mock] "GET /api/status HTTP/1.1" 200 -
[mock] "GET /api/status HTTP/1.1" 200 -
[mock] "GET /api/status HTTP/1.1" 200 -
[mock] "GET /api/apps HTTP/1.1" 200 -
[mock] CLOSE APP: chrome.exe 101
[mock] "POST /api/apps/close HTTP/1.1" 200 -
[mock] "GET /api/apps HTTP/1.1" 200 -
[mock] "GET /api/status HTTP/1.1" 200 -
[mock] "GET /api/camera/frame HTTP/1.1" 200 -
[mock] "GET /api/camera/frame HTTP/1.1" 200 -
[mock] "GET /api/camera/frame HTTP/1.1" 200 -
[mock] "GET /api/camera/frame HTTP/1.1" 200 -
[mock] "GET /api/camera/frame HTTP/1.1" 200 -
[mock] "GET /api/camera/frame HTTP/1.1" 200 -
[mock] "GET /api/camera/frame HTTP/1.1" 200 -
[mock] "GET /api/camera/frame HTTP/1.1" 200 -
[mock] "GET /api/camera/frame HTTP/1.1" 200 -
[mock] "GET /api/camera/frame HTTP/1.1" 200 -
[mock] "GET /api/camera/frame HTTP/1.1" 200 -
[mock] "GET /api/camera/frame HTTP/1.1" 200 -
[mock] "GET /api/camera/frame HTTP/1.1" 200 -
[mock] "GET /api/camera/frame HTTP/1.1" 200 -
[mock] "GET /api/camera/frame HTTP/1.1" 200 -
[mock] "GET /api/status HTTP/1.1" 200 -
[mock] LOCK COMMAND RECEIVED
[mock] "POST /api/command HTTP/1.1" 200 -
[mock] "GET /api/status HTTP/1.1" 200 -
[mock] "GET /api/status HTTP/1.1" 200 -
[mock] "GET /api/status HTTP/1.1" 200 -
[mock] "GET /api/state HTTP/1.1" 200 -
[mock] "GET /api/state HTTP/1.1" 200 -

## flow log
+ '[' 15 -gt 0 ']'
+ note 'кадров камеры получено: 15'
+ echo 'кадров камеры получено: 15'
кадров камеры получено: 15
+ echo '- кадров камеры получено: 15'
+ grep -q 'LOCK COMMAND RECEIVED' /tmp/mock.log
+ note 'команда блокировки дошла до ноутбука'
+ echo 'команда блокировки дошла до ноутбука'
команда блокировки дошла до ноутбука
+ echo '- команда блокировки дошла до ноутбука'
+ echo '== the laptop is in another network: only the internet connects them =='
== the laptop is in another network: only the internet connects them ==
+ adb logcat -d -s FIDEXE
++ grep -c relay: /tmp/app-relay-before.log
+ note 'интернет-канал перед отключением Wi-Fi: 4 строк лога'
+ echo 'интернет-канал перед отключением Wi-Fi: 4 строк лога'
интернет-канал перед отключением Wi-Fi: 4 строк лога
+ echo '- интернет-канал перед отключением Wi-Fi: 4 строк лога'
+ pkill -f mock_remote.py
+ sleep 2
+ sleep 3
+ nohup python3 tools/mock_remote.py --port 47812
+ curl -s --max-time 6 http://127.0.0.1:47812/api/ping
+ note 'ноутбук жив и работает (127.0.0.1:47812 отвечает)'
+ echo 'ноутбук жив и работает (127.0.0.1:47812 отвечает)'
ноутбук жив и работает (127.0.0.1:47812 отвечает)
+ echo '- ноутбук жив и работает (127.0.0.1:47812 отвечает)'
+ curl -s --max-time 3 http://127.0.0.1:47811/api/ping
+ note 'старый адрес ноутбука 47811 больше не отвечает — телефон в другой сети'
+ echo 'старый адрес ноутбука 47811 больше не отвечает — телефон в другой сети'
старый адрес ноутбука 47811 больше не отвечает — телефон в другой сети
+ echo '- старый адрес ноутбука 47811 больше не отвечает — телефон в другой сети'
+ relay_lock=
+ attempt=1
+ '[' 1 -le 3 ']'
+ '[' -z '' ']'
+ python3 tools/android_ui.py tap-text 'Заблокировать ноутбук'
tap-text Заблокировать ноутбук ok
+ waited=0
+ '[' 0 -lt 45 ']'
+ sleep 3
+ waited=3
+ grep -q 'LOCK COMMAND RECEIVED OVER THE INTERNET' /tmp/relay.log
+ relay_lock=yes
+ break
+ attempt=2
+ '[' 2 -le 3 ']'
+ '[' -z yes ']'
+ take_shot relay.png
+ python3 tools/android_ui.py shot docs/android/relay.png
saved docs/android/relay.png 287135 bytes
+ note 'screenshot: relay.png'
+ echo 'screenshot: relay.png'
screenshot: relay.png
+ echo '- screenshot: relay.png'
+ adb logcat -d -s FIDEXE
+ python3 tools/android_ui.py dump
+ curl -s --max-time 8 http://127.0.0.1:47812/api/state
+ cp /tmp/far-state.json docs/android/far-state.json
+ cp /tmp/mock-far.log docs/android/mock-far.txt
++ python3 -c 'import json;print(json.load(open('\''/tmp/far-state.json'\'')).get('\''commands'\'',0))'
+ FAR_COMMANDS='[]'
+ note 'команд, пришедших по локальному адресу: []'
+ echo 'команд, пришедших по локальному адресу: []'
команд, пришедших по локальному адресу: []
+ echo '- команд, пришедших по локальному адресу: []'
+ '[' '[]' = 0 ']'
+ '[' '[]' = '?' ']'
+ step_failed 'the command reached the laptop over the local network'
+ echo 'STEP FAILED: the command reached the laptop over the local network'
STEP FAILED: the command reached the laptop over the local network
+ echo '- FAIL: the command reached the laptop over the local network'
+ STATUS=1
+ '[' -n yes ']'
+ note 'блокировка через интернет (публичный брокер, E2E-шифрование) — дошла'
+ echo 'блокировка через интернет (публичный брокер, E2E-шифрование) — дошла'
блокировка через интернет (публичный брокер, E2E-шифрование) — дошла
+ echo '- блокировка через интернет (публичный брокер, E2E-шифрование) — дошла'
+ grep -q 'через интернет' /tmp/ui-relay.txt
+ note 'пульт сам переключился на интернет-канал'
+ echo 'пульт сам переключился на интернет-канал'
пульт сам переключился на интернет-канал
+ echo '- пульт сам переключился на интернет-канал'
+ cp /tmp/relay.log docs/android/relay-host.txt
+ cp /tmp/app-relay.log docs/android/app-relay.txt
+ cp /tmp/app-relay-before.log docs/android/app-relay-before.txt
+ cp /tmp/ui-relay.txt docs/android/ui-relay.txt
+ grep -q 'Интернет-канал: готов' /tmp/ui-relay.txt
+ note 'пульт показывает готовый интернет-канал'
+ echo 'пульт показывает готовый интернет-канал'
пульт показывает готовый интернет-канал
+ echo '- пульт показывает готовый интернет-канал'
+ grep -o 'text='\''Интернет-канал[^'\'']*'\''' /tmp/ui-relay.txt
+ head -1
+ '[' -s /tmp/channel.txt ']'
++ cat /tmp/channel.txt
+ note 'на экране: text='\''Интернет-канал: готов (broker.hivemq.com:8883)'\'''
+ echo 'на экране: text='\''Интернет-канал: готов (broker.hivemq.com:8883)'\'''
на экране: text='Интернет-канал: готов (broker.hivemq.com:8883)'
+ echo '- на экране: text='\''Интернет-канал: готов (broker.hivemq.com:8883)'\'''
+ echo '# Android UI check — CI report'
+ echo
+ echo 'Собрано автоматически: эмулятор Android, настоящий APK, мок-ноутбук.'
+ echo
++ date -u '+%Y-%m-%d %H:%M'
+ echo '- время (UTC): 2026-12-02 19:29'
+ echo '- коммит: c315fcaa75aadad409ecd578d91796266a194353'
++ '[' 1 -eq 0 ']'
++ echo 'есть провалы'
+ echo '- итог: есть провалы'
+ echo
+ cat /tmp/checks.txt
+ echo
+ echo '## Скриншоты в папке'
+ echo
+ ls -1 docs/android
+ sed 's/^/- /'
+ echo STATUS=1
STATUS=1
+ exit 1

## connect screen dump
TextView       (55, 197, 143, 285) clickable=False text='F'
TextView       (171, 207, 373, 274) clickable=False text='FIDEXE'
TextView       (395, 214, 545, 268) clickable=False text='REMOTE'
TextView       (937, 197, 1025, 285) clickable=True text='?'
TextView       (55, 335, 1025, 520) clickable=False text='Ноутбук под рукой,\nгде бы вы ни были'
TextView       (55, 542, 1025, 638) clickable=False text='Введите 6 цифр из настроек FIDEXE на ноутбуке — и пульт откроется.'
TextView       (99, 721, 981, 769) clickable=False text='Так работает и дома, и на улице'
TextView       (99, 786, 981, 965) clickable=False text='Код свяжет телефон с ноутбуком. Дальше пульт работает по Wi-Fi, а если сети ноутбука рядом нет — через зашифрованный интернет: ни портов, ни настроек роутера.'
TextView       (99, 1093, 981, 1141) clickable=False text='Ноутбук'
TextView       (99, 1191, 981, 1323) clickable=True text='Найти ноутбук в Wi-Fi'
TextView       (99, 1362, 981, 1403) clickable=False text='или укажите адрес вручную'
EditText       (99, 1420, 981, 1552) clickable=True text='192.168.1.10:47811'
TextView       (99, 1674, 981, 1722) clickable=False text='Код с ноутбука'
TextView       (99, 1739, 981, 1830) clickable=False text='FIDEXE на ноутбуке → «Настройки» → крупные 6 цифр внизу страницы. Они меняются каждую минуту.'
EditText       (99, 1863, 981, 2034) clickable=True text='000 000'
TextView       (99, 2062, 981, 2072) clickable=True text='Войти по коду'

## control screen dump
TextView       (55, 166, 143, 254) clickable=False text='F'
TextView       (171, 176, 373, 243) clickable=False text='FIDEXE'
TextView       (395, 183, 545, 237) clickable=False text='REMOTE'
TextView       (937, 166, 1025, 254) clickable=True text='?'
TextView       (105, 342, 700, 419) clickable=False text='DESKTOP-DEMO'
TextView       (105, 419, 700, 460) clickable=False text='GitHub — FIDEXE (mock)'
TextView       (700, 357, 975, 445) clickable=True text='Отключиться'
TextView       (105, 518, 695, 567) clickable=False text='●  На связи · Wi-Fi'
TextView       (695, 499, 975, 587) clickable=True text='Найти заново'
TextView       (105, 587, 975, 650) clickable=False text='Интернет-канал: готов (broker.hivemq.com:8883)'
TextView       (55, 755, 1025, 803) clickable=False text='Статистика'
TextView       (99, 864, 479, 905) clickable=False text='Экран сегодня'
TextView       (99, 916, 479, 987) clickable=False text='4 ч 24 мин'
TextView       (601, 864, 981, 905) clickable=False text='Сейчас в фокусе'
TextView       (601, 916, 981, 987) clickable=False text='chrome'
TextView       (99, 1092, 479, 1133) clickable=False text='Буфер обмена'
TextView       (99, 1144, 479, 1215) clickable=False text='42 записей'
TextView       (601, 1092, 981, 1133) clickable=False text='Трекинг'
TextView       (601, 1144, 981, 1215) clickable=False text='Активен'
TextView       (55, 1309, 1025, 1573) clickable=True text='Заблокировать ноутбук'
TextView       (55, 1601, 523, 1739) clickable=True text='Спящий режим'
TextView       (557, 1601, 1025, 1739) clickable=True text='Пауза трекинга'
TextView       (55, 1778, 1025, 1822) clickable=False text='Интернет-связь готова: broker.hivemq.com:8883'
TextView       (55, 1833, 1025, 1915) clickable=False text='Команда выполняется сразу после нажатия — дома по Wi-Fi, вдали от дома через зашифрованный интернет.'
TextView       (72, 1993, 384, 2072) clickable=True text='Пульт'
TextView       (384, 1993, 696, 2072) clickable=True text='Камера'
TextView       (696, 1993, 1008, 2072) clickable=True text='Приложения'

## logcat (app)
