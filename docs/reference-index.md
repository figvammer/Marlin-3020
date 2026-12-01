# Каталог источников документации

Здесь собраны ссылки на документацию и исходники, которые используются при переводе
станка 3020-PRO MAX на Marlin. Сами файлы лежат локально в `reference/`
(папка в `.gitignore`, в репозиторий не попадает), а этот файл версионируется.

Правило: локально храним **полные копии** репозиториев и мануалов, без sparse-выборок.
Если у источника нет файла лицензии — считаем его справочным материалом и не копируем
код оттуда в проект.

## Ссылки

| Источник | Что это | Лицензия | Локально |
| --- | --- | --- | --- |
| [MarlinFirmware/Marlin](https://github.com/MarlinFirmware/Marlin) | прошивка, ветка `bugfix-2.1.x` | GPL-3.0 | не в `reference/`, подключён как remote `upstream` |
| [gnea/grbl](https://github.com/gnea/grbl) | GRBL, штатная прошивка станка | GPL-3.0 | `reference/grbl`, тег `v1.1f.20170801`, полная история |
| [bigtreetech/BIGTREETECH-SKR-V1.3](https://github.com/bigtreetech/BIGTREETECH-SKR-V1.3) | SKR V1.4 / Turbo: схемы, пины, готовые прошивки (папка `BTT SKR V1.4`) | нет файла лицензии | `reference/skr-v1.4` |
| [bigtreetech/BIGTREETECH-Stepper-Motor-Driver](https://github.com/bigtreetech/BIGTREETECH-Stepper-Motor-Driver) | TMC2226/TMC2209: мануалы, даташиты, схемы | нет файла лицензии | `reference/btt-drivers` |
| [bigtreetech/BIGTREETECH-TFT35-V3.0](https://github.com/bigtreetech/BIGTREETECH-TFT35-V3.0) | TFT35 V3.0: прошивки, мануалы | нет файла лицензии | `reference/tft35-v3.0` |
| [positron96/cnc3018-offline-controller](https://github.com/positron96/cnc3018-offline-controller) | реверс-схема и альтернативная прошивка оффлайн-пульта (STM32) | MIT | `reference/offline-controller` (схемы, фото, `original.hex`) + `reference/offline-controller-src` (полный клон) |
| [bigtreetech/docs](https://github.com/bigtreetech/docs) | общая документация BTT по платам | нет файла лицензии | по необходимости |
| [grblHAL](https://github.com/grblHAL/core) | 32-битный наследник GRBL | GPL-3.0 | не скачан, только как альтернатива |

Локальный архив занимает ≈ 640 МБ (рабочие копии полных клонов).
Клон `grbl` стоит на теге `v1.1f.20170801` в detached HEAD — чтобы сравнить с последним
релизом, достаточно `git -C reference/grbl checkout v1.1h.20190825`.

## Смежные материалы

- [Marlin Documentation](https://marlinfw.org/docs/basics/install.html) — установка и сборка.
- [BTT SKR V1.4 wiki](https://github.com/bigtreetech/BIGTREETECH-SKR-V1.3/tree/master/BTT%20SKR%20V1.4) — распиновка, джамперы UART.

## Обновление локальных копий

```powershell
cd D:\proj\m_marlin_3020\Marlin-3020\reference
git -C skr-v1.4 pull
git -C btt-drivers pull
git -C tft35-v3.0 pull
git -C offline-controller-src pull
git -C grbl fetch --tags
```

`reference/` не попадает в Git, поэтому это локальный архив: при переезде на другую
машину его нужно скопировать отдельно (или переклонировать по ссылкам выше).
