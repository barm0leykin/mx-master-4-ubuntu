# mx-master-4-ubuntu

Установка [Logitech MX Master 4](https://www.logitech.com/ru-ru/products/combos/mx-master-4-wireless-mouse.html) «на максимум» на Ubuntu 22.04 (KDE Plasma, X11 или Wayland) без Logitech Options+.

Проверено на Ubuntu 22.04 / Plasma 5.24.7: в X11 — до добавления Wayland-поддержки, в Wayland — после. На других версиях Ubuntu не проверял.

Что получается в итоге:

- **жестовая кнопка** (под большим пальцем): вверх/вниз — все окна / сетка столов, влево/вправо — Alt+Tab, короткое нажатие — меню приложений;
- **haptic-кнопка** («Actions Ring»): радиальное меню [Kando](https://github.com/kando-menu/kando) у курсора (~0.3 с), с Терминалом, Файлами, Браузером, Скриншотом (flameshot), подменю «Окна» и «Репозитории» (VS Code с нужными репо);
- **автофиксы**: сброс трещотки при сне мыши и развал привязок после suspend ПК чинятся сами (systemd);
- средний клик, боковые кнопки, колесо, DPI, хаптика — настраиваются через [Solaar](https://github.com/pwr-Solaar/Solaar) (GUI в трее / CLI).

## Требования

- Ubuntu 22.04+ (KDE; **X11 или Wayland** — установщик сам определяет версию и отличия);
- мышь спарена по Bluetooth (или Logi Bolt);
- доступ в интернет (GitHub, PyPI, conda-forge, apt) и sudo.

### Отличия по версиям и сессиям (учтено в install.sh)

| Версия / сессия | Что отличается | Как обрабатывается |
|---|---|---|
| 22.04 (jammy) | В системной libstdc++ нет GLIBCXX_3.4.32 — Kando 3.x не стартует; пакет FUSE называется `libfuse2` | Ставится libstdc++-shim из conda-forge, wrapper подставляет его через LD_PRELOAD |
| 24.04 (noble) и новее | GLIBCXX_3.4.32 уже в системе; FUSE-пакет переименован в `libfuse2t64` | Shim не скачивается, wrapper сам пропускает LD_PRELOAD; ставится `libfuse2t64` |
| **KDE Wayland, KWin < 5.25** (22.04) | У KWin нет `workspace.cursorPos`, а в KWin 5 он ещё и передаёт класс окна не тем типом — родной скрипт Kando падает, меню по кнопке не открывается | Ставится сервис **mx4-cursor-pos**: патчит скрипт Kando, сам находит курсор (через прозрачный layer-shell) и компенсирует смещение окна меню, чтобы пирог был под курсором |
| KDE Wayland, KWin ≥ 5.25 (24.04, Plasma 5.27) и Plasma 6 | Позиция курсора в KWin есть; в KWin 5.24 класс окна передаётся не тем типом (в 5.27 не проверял) | Скрипт патчится так же; при наличии `workspace.cursorPos` используется родная ветка Kando |
| Plasma 6 (24.04+ бэкпорты, 26.04) | Нет дефолтных Ctrl+F10 (Present Windows) и Ctrl+F8 — в Plasma 6 их заменил Overview | Установщик предупреждает; после установки поправьте в `~/.config/solaar/rules.yaml` жесты вверх/вниз под свои комбинации |

## Установка

```bash
git clone https://github.com/barm0leykin/mx-master-4-ubuntu.git && cd mx-master-4-ubuntu
bash install.sh          # спросит sudo один раз; повторный запуск безопасен
```

Затем **перелогиньтесь** (группа `input`).

### Финальные шаги, если мышь спала при установке

```bash
solaar config "MX Master 4" divert-keys "Mouse Gesture Button" "Жесты мышью"
solaar config "MX Master 4" divert-keys "Haptic" "Жесты мышью"
solaar config "MX Master 4" reprogrammable-keys "Middle Button" "Mouse Middle Button"
```

### Проверка

```bash
systemctl --user status solaar.service     # active
solaar config "MX Master 4" divert-keys    # Mouse Gesture Button и Haptic = «Перенаправлено»
systemctl --user list-timers mx4-ratchet*  # таймер трещотки
# только Wayland:
systemctl --user status mx4-cursor-pos     # active (running); в X11 — inactive, это норма
mx4-cursor-pos --probe                     # текущая позиция курсора, например «1202 625  (18 мс)  output DP-2»
```

Дальше — руками: жесты мышью, клик по силовой кнопке под большим пальцем → пирог-меню.

## Что куда ставится

| Компонент | Файлы |
|---|---|
| Solaar 1.1.20 | `~/.local/venvs/solaar` (+ `websocket-client`, `pywayland`), симлинк `~/.local/bin/solaar` |
| Драйвер-обвязка | `~/.local/bin/{solaar-start,kando,kando-show-menu,mx4-fix-ratchet,mx4-resume-fix,mx4-cursor-pos}` |
| Systemd (user) | `~/.config/systemd/user/{solaar,mx4-ratchet.{service,timer},mx4-resume,mx4-cursor-pos}.service` |
| Автозапуск | `~/.config/autostart/{solaar,kando}.desktop` |
| Конфиги | `~/.config/solaar/rules.yaml`, `~/.config/kando/{menus,config}.json` |
| Kando | `~/Applications/Kando-3.0.1-x86_64.AppImage` + `~/lib/conda` (libstdc++) |
| Wayland-протоколы | `wayland-protocols/*.xml` в репозитории → генерируется `pywayland/protocol/wlr_layer_shell_unstable_v1.py` в venv |
| Root | `/etc/udev/rules.d/99-solaar-uinput.rules`, `/usr/lib/systemd/system-sleep/mx4-resume.hook` |

Существующие конфиги перед заменой бэкапятся в `~/backup/mx4-install-<дата>/`.

## Как это работает

- **Solaar** (user-сервис `solaar.service`) держит HID++ сессию с мышью: правила жестов (`rules.yaml`) и синтез клавиш через `/dev/uinput` (на него выдаются права udev-правилом). Жест срабатывает при отпускании кнопки.
- **Kando** поднимается автозапуском через wrapper `~/.local/bin/kando`; его меню открывается скриптом `kando-show-menu` через WebSocket IPC (порт динамический, `~/.config/kando/ipc-info.json`) — без загрузки второго экземпляра Electron. Триггер — правило Solaar на клик haptic-кнопки (она переведена в режим «Жесты мышью»).
- **Меню в Wayland (mx4-cursor-pos).** Kando в Wayland-сессии спрашивает позицию курсора у KWin через скрипт `~/.config/kando/session/kwin_scripts/get-info.js`. В KWin 5.24 этот скрипт падает (`workspace.cursorPos` не существует), и меню не открывается. Сервис `mx4-cursor-pos` (запускает его wrapper Kando) делает три вещи:
  1. патчит `get-info.js` (Kando перезаписывает файл при каждом своём старте — сервис возвращает патч за ~1 с): если `workspace.cursorPos` нет, скрипт лишь передаёт сервису заголовок, класс активного окна и рабочие области экранов;
  2. по этому вызову сервис узнаёт позицию курсора и сам вызывает `menu.kando.Kando.sendWMInfo` — то, что в родном скрипте делает KWin;
  3. сдвигает переданные координаты на смещение окна меню, чтобы пирог оказался ровно под курсором: окно позиционирует KWin (центрирует его в рабочей области, без панелей), а Kando считает экраном весь монитор и без поправки рисовал пирог выше курсора.

  Позиция курсора: на каждый монитор на 20–70 мс натягивается невидимый слой поверх всего; KWin сам сообщает координаты указателя внутри того слоя, где стоит курсор. Почему скрипт не делает всё сам: Kando останавливает скрипт сразу после запуска, асинхронный ответ в него не успевает, а синхронный вызов заблокировал бы KWin, пока сервис ждёт от него же обработки этого слоя. Журнал: `journalctl --user -u mx4-cursor-pos`. В X11-сессии сервис сразу завершается — там Kando работает своим X11-бэкендом.
- **Трещотка**: режим хранится в мыши и сбрасывается при её сне — `mx4-ratchet.timer` раз в 2 минуты проверяет и возвращает (пишет только при расхождении).
- **Suspend**: слушатель Solaar умирает на disconnect мыши, а мышь сбрасывает divert-режимы. Хук `/usr/lib/systemd/system-sleep/mx4-resume.hook` после пробуждения запускает `mx4-resume.service`: перезапуск Solaar, пере-применение divert-режимов, страховка Kando. Журнал: `/tmp/mx4-resume.log`.

## Редактирование меню Kando

GUI: трей → Settings (или `kando --settings`), вкладка Menus. Правки руками — в `~/.config/kando/menus.json` (затем перезапустить Kando: `pkill -x kando; ~/.local/bin/kando &`). Команды пунктов выполняются через `/bin/sh -c`.

Чтобы добавить репозиторий VS Code: пункт с командой `code ~/путь/к/репо` (в подменю «Репозитории» уже есть примеры).

## Известные особенности

- **Kando в Wayland запускать через wrapper** (`~/.local/bin/kando`, так и делает автозапуск) — он стартует сервис `mx4-cursor-pos`. Запущенный напрямую AppImage в Wayland-сессии на KWin < 5.25 меню по кнопке не откроет.
- **Курсор над панелью в Wayland.** Меню открывается ровно под курсором. Если курсор над панелью (нижние ~50 px), пирог центрируется под ней, и Kando сам отодвигает меню от края экрана — оно целиком видно выше панели. Проверено на трёх мониторах с панелью внизу и масштабом 100%; вертикальные панели и другой масштаб не проверял.
- **Жесты в Wayland.** Работают так же, как в X11: клавиши, синтезированные через `/dev/uinput` (так работает KeyPress в Solaar), KWin обрабатывает.
- Жесты требуют запущенный `solaar.service`. Имена клавиш в `rules.yaml` — строго X11-keysyms (`Control_L`, `Alt_L`, …), порядок правил — от специфичных к общим: клик-правила обязаны называть кнопку (`[Mouse Gesture Button]`, `[Haptic]`), пустой `[]` съест клик любой кнопки.
- Kando 3.0.1 на Ubuntu 22.04 требует GLIBCXX_3.4.32 — ставится shim из conda-forge (п.4 установщика). На свежих дистрибутивах не нужен.
- Средний клик слетает двумя независимыми способами: `divert-keys "Middle Button"` должно быть «Обычное», `reprogrammable-keys "Middle Button"` — «Mouse Middle Button».
- logiops не ставить параллельно с Solaar — конфликтуют за hidraw.

## Удаление

```bash
bash uninstall.sh          # пользовательская часть
bash uninstall.sh --full   # всё, включая venv/AppImage/root-файлы
```

## Ссылки

- [Solaar](https://github.com/pwr-Solaar/Solaar) · [правила Solaar](https://github.com/pwr-Solaar/Solaar/blob/master/docs/rules.md) · [issue по MX Master 4](https://github.com/pwr-Solaar/Solaar/issues/2964)
- [Kando](https://github.com/kando-menu/kando) · [IPC-интерфейс](https://kando.menu/ipc-interface)
- [pywayland](https://github.com/flacjacket/pywayland) · [wlr-layer-shell](https://github.com/swaywm/wlr-protocols/blob/master/unstable/wlr-layer-shell-unstable-v1.xml)
- [logiops TESTED.md](https://github.com/PixlOne/logiops/blob/master/TESTED.md)
- [ArchWiki: Logitech MX Master](https://wiki.archlinux.org/title/Logitech_MX_Master)
