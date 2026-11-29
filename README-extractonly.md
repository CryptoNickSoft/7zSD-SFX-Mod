# Сценарии в одном контейнере: `ExtractOnly` и `ExtractOnlyList`

Сборка 1.8.0.4001, ядро 7-Zip 26.06.

## Что делает

Один большой архив-контейнер содержит папки-сценарии. Ключ `-ExtractOnly="папка"` указывает модулю, какую папку считать корнем архива:

```
container.7z
  taskA\app.sfx.config.txt      InstallPath=..., RunProgram=...
  taskA\data.txt
  taskA\sub\extra.txt
  taskB\app.sfx.config.txt      свой InstallPath и свой RunProgram
  taskB\data.txt
  common\shared.txt             без своего конфига
```

```
loader.exe container.7z -ExtractOnly="taskA"
loader.exe container.7z -ExtractOnly=taskA              (кавычки не обязательны)
loader.exe container.7z -ExtractOnly="taskA" -ExtractMaskInclude="sub\*"
```

Модуль берёт конфиг только из выбранной папки, считает её корнем (пути срезаются) и распаковывает содержимое туда, куда велит конфиг сценария.

`-ExtractOnlyList` — список сценариев:

```
loader.exe container.7z -ExtractOnlyList              окно со списком
loader.exe container.7z -ExtractOnlyList="list.txt"   список в файл (UTF-8)
```

```
taskA  [config]
common
taskB  [config]
```

По строке на папку, у папок со своим `*.sfx.config*` пометка `[config]`. Ничего не распаковывается, код 0; если файл записать не удалось — код 4. Параметр работает и из конфига (`ExtractOnlyList="list.txt"`).

## Две копии лоадера на одном архиве

Чтение архива параллельно безопасно: модуль открывает контейнер только на чтение. Конфликт возникает на записи — когда обе копии распаковывают в одну и ту же папку.

| Сценарий | Результат |
|---|---|
| разные `InstallPath` | оба код 0, файлы целы (SHA-256 совпал) |
| один `InstallPath`, одна папка сценария | один код 0, второй 8 (`[extract] FAILED`) |
| разные папки сценариев, общий `InstallPath`, совпадающие имена | один 0, второй 8 |
| `SingleInstance="1"` | второй экземпляр выходит с кодом 0 сразу |
| `-InstallPath="out\pid_%SfxVarPID%"` | оба 0, у каждого своя папка |
| общий `LogFile` | оба 0, строки запусков перемешиваются |

Механика: файл создаётся без `FILE_SHARE_WRITE`, второй процесс получает sharing violation → `seCreateFile` → код 8 (`ERRC_EXTRACT`), возможна частичная распаковка. Лог пишется через `FILE_APPEND_DATA` с `FILE_SHARE_READ` — атомарности нет.

Как делать правильно: разные `InstallPath` на сценарий; `SingleInstance="1"`/`"2"`; `%SfxVarPID%` в `InstallPath`; отдельный лог на запуск.

## Файлы

- `sources/7zSfxMod.h` — параметры `ExtractOnly`, `ExtractOnlyList`;
- `sources/7zSfxModInt.h` — глобалы префикса и флага списка, `SfxPathUnderExtractOnly()`;
- `sources/main.cpp` — валидация имени, префикс, скоупинг, перечисление папок для списка, лог;
- `sources/cmdline.cpp` — разбор `-ExtractOnly=` и `-ExtractOnlyList[=файл]`;
- `sources/ExtractEngine.cpp` — извлечение с префиксом.

Полная справка — `7zSD_RU_plus.chm` / `7zSD_EN_plus.chm` в комплектах релиза.
