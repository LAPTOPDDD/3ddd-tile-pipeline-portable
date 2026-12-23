# 3ddd-tile-pipeline — переносимый архив

[⬇ Скачать 3ddd-tile-pipeline-portable.zip](https://github.com/LAPTOPDDD/3ddd-tile-pipeline-portable/raw/main/3ddd-tile-pipeline-portable.zip)

Самодостаточная сборка скилла `3ddd-tile-pipeline` **вместе со всеми вызываемыми скриптами** и относительными путями внутри.

## Развёртывание

Распакуйте `3ddd-tile-pipeline-portable.zip` в папку `.agents` на другой машине:

```
C:\Users\<ИМЯ_ПОЛЬЗОВАТЕЛЯ>\.agents\
```

В архиве уже лежит `skills\3ddd-tile-pipeline\` — после распаковки скилл сразу готов к работе. Копировать что-либо в `D:\3DDD\` **не нужно**: все зависимости (`vendor\full-automat`, `vendor\packmodel`, `vendor\blend2corona-v2`, `vendor\stream-render`) лежат внутри скилла и связаны относительными путями.

## Что нужно на машине

- Adobe Substance 3D Designer (`sbscooker.exe`, `sbsrender.exe`)
- Autodesk 3ds Max 2024 + Corona Renderer 13 (`3dsmaxbatch.exe`, `CoronaLegacyMtl`)
- WinRAR (`WinRAR.exe`)
- Python 3.10+ (`opencv-python`, `numpy`)
- Интерьерные HDRI: `D:\HDRI\` (по умолчанию `wooden_studio_02_4k.exr`, путь меняется в `work\tile_config.json`)

Подробности — в `skills\3ddd-tile-pipeline\README_ПЕРЕНОС.txt` и `SKILL.md` внутри архива.

Исходный репозиторий скилла (исходники без патчей путей): https://github.com/LAPTOPDDD/3ddd-tile-pipeline
