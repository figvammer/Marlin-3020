<p align="center"><img src="buildroot/share/pixmaps/logo/marlin-outrun-nf-500.png" height="150" alt="Marlin logo" /></p>

<h1 align="center">Marlin-3020</h1>

<p align="center">
  <a href="/LICENSE"><img alt="License: GPL-3.0" src="https://img.shields.io/badge/license-GPL--3.0-blue"></a>
  <a href="//github.com/MarlinFirmware/Marlin"><img alt="Based on Marlin 2.1.x" src="https://img.shields.io/badge/based%20on-Marlin%202.1.x-orange"></a>
  <img alt="Machine: CNC 3020" src="https://img.shields.io/badge/machine-CNC%203020-green">
  <a href="//github.com/figvammer/Marlin-3020"><img alt="GitHub" src="https://img.shields.io/badge/github-figvammer%2FMarlin--3020-181717?logo=github"></a>
</p>

> **Это не официальный Marlin.** Данный репозиторий — форк [MarlinFirmware/Marlin](//github.com/MarlinFirmware/Marlin), адаптированный под станок **CNC 3020**. Вопросы по этому форку и его конфигурации адресуйте сюда; баги оригинального кода — в [Issue Queue апстрима](//github.com/MarlinFirmware/Marlin/issues).

---

## О проекте

Прошивка для станка **CNC 3020** на базе Marlin 2.1.x (ветка `bugfix-2.1.x`). Цель — получить предсказуемую и удобную в настройке прошивку под конкретное железо станка, не ломая совместимость с основным кодом Marlin.

Как и ветка `bugfix-2.1.x` в апстриме, эта ветка является рабочей: **используйте с осторожностью**, обновления апстрима могут требовать повторной проверки конфигурации.

### Статус

| Что | Состояние |
| --- | --- |
| База | `MarlinFirmware/Marlin` @ `bugfix-2.1.x` (синхронизация по мере выхода обновлений) |
| Конфигурация станка | Плата `BOARD_BTT_SKR_V1_4_TURBO`, драйверы TMC2226 (как `TMC2209` UART), окружение `LPC1769` |
| Проверка на железе | **TODO:** указать, на каком станке/плате проверялось и что именно |
| Известные ограничения | **TODO:** перечислить |

## Отличия от апстрима

Если форк только создан, отличий ещё нет — заполните таблицу по мере внесения изменений. Так пользователям сразу будет понятно, за что отвечает именно этот репозиторий.

| Изменение | Файлы | Зачем |
| --- | --- | --- |
| Плата `BOARD_BTT_SKR_V1_4_TURBO` | `Marlin/Configuration.h` | Работа на LPC1769, окружение `LPC1769` |
| Драйверы TMC2226 как `TMC2209` | `Marlin/Configuration.h` | UART-совместимость; переключатели UART на плате должны быть включены |
| Шпиндель / лазер | `Marlin/Configuration_adv.h` | **TODO:** PWM, Enable, Dir, диапазон S |
| Рабочая зона 300×200×72 | `Marlin/Configuration.h` | `X_BED_SIZE`, `Y_BED_SIZE`, `Z_MAX_POS` под 3020-PRO MAX |
| TFT35 V3.0.1 | — | Дисплей со своей прошивкой, драйвер в Marlin не требуется |

> Не удаляйте заголовки с copyright и файл `LICENSE`: Marlin распространяется по GPL-3.0, и производный форк обязан сохранять лицензию и исходники.

## Оборудование

| Компонент | Значение |
| --- | --- |
| Станок | CNC 3020-PRO MAX, рабочая зона 300 × 200 × 72 мм |
| Штатная плата | GRBL 1.1f-совместимая, 8-бит, драйверы A4988 (планируется замена) |
| Целевая плата / MCU | BigTreeTech SKR V1.4 Turbo, LPC1769 (`BOARD_BTT_SKR_V1_4_TURBO`) |
| Целевые драйверы | TMC2226 × 4 — настраиваются как `TMC2209` (UART) |
| Дисплей | BigTreeTech TFT35 V3.0.1 — своя прошивка / Marlin Mode |
| Шпиндель | щёточный DC, 300 Вт, 12 000 об/мин (**TODO:** способ управления) |
| Питание | 48 В, 10.4 А; для SKR нужен DC-DC 48 → 24 В |
| Endstops | **TODO:** тип и расположение |

Подробный паспорт и план перевода: [docs/hardware-cnc3020-pro-max.md](docs/hardware-cnc3020-pro-max.md).
Ссылки на схемы, мануалы и исходники: [docs/reference-index.md](docs/reference-index.md).

## Быстрый старт

1. Установите [VS Code](//code.visualstudio.com/download) и расширение [PlatformIO IDE](//platformio.org/), либо используйте [Auto Build Marlin](//marlinfw.org/docs/basics/auto_build_marlin.html).
2. Клонируйте репозиторий:
   ```sh
   git clone https://github.com/figvammer/Marlin-3020.git
   cd Marlin-3020
   ```
3. Откройте папку `Marlin-3020` как проект PlatformIO (корень репозитория, не папку `Marlin/`).
4. Отредактируйте конфигурацию под своё железо:
   - `Marlin/Configuration.h` — плата (`MOTHERBOARD`), порт, кинематика, endstops, скорости, дисплей;
   - `Marlin/Configuration_adv.h` — шпиндель/лазер (`SPINDLE_FEATURE` / `LASER_FEATURE`), PWM, safety;
   - `Marlin/Version.h` — имя машины и `SOURCE_CODE_URL` (если прошивка передаётся пользователям, укажите URL этого форка);
   - `platformio.ini` / `ini/*.ini` — окружение сборки под вашу плату.
5. Соберите и прошейте:
   ```sh
   platformio run -e <environment>
   platformio run -e <environment> -t upload
   ```
   где `<environment>` — имя окружения из `platformio.ini`; для вашей платы это `LPC1769`.
6. Перед запуском шпинделя проверьте направления осей, endstops и аварийное отключение **без** установленного инструмента.

## Настройка под ЧПУ

Marlin изначально рассчитан на 3D-принтеры, поэтому для фрезерования/гравировки важно явно проверить:

- `MOTHERBOARD BOARD_BTT_SKR_V1_4_TURBO` и пины `Marlin/src/pins/lpc1769/pins_BTT_SKR_V1_4_TURBO.h`;
- драйверы TMC2226 заданы как `TMC2209` в `Marlin/Configuration.h` — включите UART-переключатели на SKR 1.4 Turbo и проверьте адреса драйверов;
- `SPINDLE_FEATURE` или `LASER_FEATURE` в `Marlin/Configuration_adv.h` (секция `@section cnc`) — включает `M3`, `M4`, `M5`;
- `SPINDLE_LASER_ACTIVE_STATE`, `SPINDLE_LASER_USE_PWM`, `SPINDLE_LASER_PWM_INVERT`, `SPINDLE_LASER_FREQUENCY` — уровень включения, PWM и его частота; выводы задаются в файле пинов (`SPINDLE_LASER_PWM_PIN`, `SPINDLE_DIR_PIN`, `SPINDLE_LASER_ENA_PIN`);
- `AIR_EVACUATION` / `AIR_ASSIST` — опциональное управление пылеудалением и обдувом (`M10`/`M11`, `M8`/`M9`);
- `USE_X_MAX`, `USE_Y_MAX`, `USE_Z_MAX` и `Z_SAFE_HOMING` — безопасный хоминг при работе с фрезой.

Подробнее о режимах лазера/шпинделя: [docs/Cutter.md](docs/Cutter.md) и [Marlin: Laser/Spindle](//marlinfw.org/docs/configuration/laser_spindle.html).

**Безопасность:** станок с фрезой или лазером опаснее принтера. Проверьте концевики, направление вращения шпинделя, отсутствие ложных команд `M3` и наличие физического аварийного выключения. Прошивка не заменяет электронную защиту и защитные очки.

## Синхронизация с апстримом

В форке уже настроен remote `upstream` (проверить: `git remote -v`). Если его нет:

```sh
git remote add upstream https://github.com/MarlinFirmware/Marlin.git
```

Порядок обновления:

```sh
git fetch upstream bugfix-2.1.x
git rebase upstream/bugfix-2.1.x
git push --force-with-lease origin bugfix-2.1.x
```

Форк персональный, все коммиты в нём свои, поэтому используется **rebase**, а не merge: история остаётся линейной и читается как последовательность изменений без merge-коммитов. Побочный эффект — rebase переписывает хеши ваших коммитов, поэтому после него нужен `push --force-with-lease`.

`--force-with-lease` вместо `--force` — страховка: push пройдёт, только если на `origin` нет коммитов, которых у вас локально нет.

Конфликты обычно возникают только в `Marlin/Configuration.h`, `Marlin/Configuration_adv.h` и `Marlin/Version.h`. После rebase проверьте сборку.

Не делайте `git reset --hard upstream/bugfix-2.1.x` — это сотрёт ваши изменения.

## Полезные ссылки

**Marlin:**
- [Официальная документация Marlin](//marlinfw.org/)
- [Конфигурации MarlinFirmware/Configurations](//github.com/MarlinFirmware/Configurations/tree/bugfix-2.1.x)
- [Список G-code команд](//marlinfw.org/docs/gcode/G000-G001.html)
- [Руководства контрибьюторов репозитория](buildroot/skills/README.md)
- [Описание архитектуры кода](AGENTS.md)

**Железо BTT (reference):**
- [BTT SKR V1.4 / V1.4 Turbo — hardware, pinout, прошивки](//github.com/bigtreetech/BIGTREETECH-SKR-V1.3/tree/master/BTT%20SKR%20V1.4)
- [SKR V1.4 Turbo — pinout (JPG)](//github.com/bigtreetech/BIGTREETECH-SKR-V1.3/blob/master/BTT%20SKR%20V1.4/Hardware/SKR-V1.4-Turbo-pinout.jpg)
- [Документация BTT: SKR V1.4](//github.com/bigtreetech/docs/blob/master/docs/SKR%20V1.4.md)
- [TMC2226 — manual/datasheet в репо драйверов](//github.com/bigtreetech/BIGTREETECH-Stepper-Motor-Driver/tree/master/TMC2226)
- [BTT TFT35 V3.0 — репозиторий прошивок/файлов](//github.com/bigtreetech/BIGTREETECH-TFT35-V3.0)

Локальные мануалы/даташиты складывайте в `reference/` — эта папка в `.gitignore` и не попадает в репозиторий.

## Лицензия и атрибуция

Этот проект — производная работа на базе [Marlin](//github.com/MarlinFirmware/Marlin), распространяемая по лицензии [GPL-3.0](/LICENSE). Оригинальный логотип Marlin — Ahmet Cem TURAN ([@ahmetcemturan](//github.com/ahmetcemturan)). Авторские права на код Marlin принадлежат его авторам; изменения форка — [@figvammer](//github.com/figvammer).

GPL требует сохранять открытым исходный код и передавать его пользователям вместе с прошивкой (или по запросу). Поэтому бинарные файлы и прошивки лучше публиковать вместе с этим репозиторием и не удалять `SOURCE_CODE_URL` из `Marlin/Version.h`.
