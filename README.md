# Astra | Astrophotography Stacking & Processing

<img src="assets/astra.png" alt="Astra" width="72"><br>
<sub>by yazdes4</sub>

## Сложение и обработка астрофотографий

В **Astra by yazdes4** можно совместить кадры по звёздам, сложить серию в один снимок и обработать его. Astra работает в Windows и Linux. В ней можно открыть FITS, XISF, TIFF и RAW с фотоаппаратов.

Astra is astrophotography software for Windows and Linux. Align and stack images by the stars, then process the result. Open FITS, XISF, TIFF and camera RAW files.

## Скачать Astra / Download Astra

[Последний релиз на GitHub / Latest release](https://github.com/yazdes4/Astra/releases/latest) · [Что нового в Astra 2.1.2 / Release notes](https://github.com/yazdes4/Astra/releases/tag/v2.1.2)

| Astra 2.1.2 | Как запустить / How to run |
| --- | --- |
| [Windows x64 · Установщик / Installer (.exe)](https://github.com/yazdes4/Astra/releases/download/v2.1.2/Astra-Setup-2.1.2.exe) | Запустите установщик. / Run the installer. |
| [Windows x64 · Без установки / Portable (.zip)](https://github.com/yazdes4/Astra/releases/download/v2.1.2/Astra-Portable-2.1.2.zip) | Распакуйте архив и откройте `Astra.exe`. / Extract the archive and run `Astra.exe`. |
| [Linux x64 · CPU (.tar.gz)](https://github.com/yazdes4/Astra/releases/download/v2.1.2/Astra-Linux-2.1.2.tar.gz) | Распакуйте архив и запустите `./Astra` из папки программы. / Extract the archive and run `./Astra` from the extracted folder. |

[Все версии / All releases](https://github.com/yazdes4/Astra/releases)

В портативную версию для Windows входят Python и основные зависимости. Внешние инструменты, ИИ-модели и CUDA устанавливаются отдельно. Для продуктов RC-Astro нужна лицензия. В Linux снимки обрабатывает процессор.

The Windows portable build includes Python and core dependencies. External tools, AI models and CUDA are installed separately. RC-Astro products require a license. The Linux build uses the CPU for image processing.

![Модуль сложения астрофотографий в Astra / Astra image stacking module](screenshots/stack-module.png)

## Что можно сделать в Astra

- Совместить и сложить кадры с отбраковкой выбросов, использовать Drizzle.
- Проверить снимок на смаз, градиент фона, шум и пересветы в инструменте «Анализ кадра».
- Выровнять фон, растянуть гистограмму, настроить кривые и подобрать цветовую палитру.
- Отделить звёзды от фона, создать маску и отретушировать снимок.
- Определить координаты снимка по звёздам с помощью астрометрического решения.
- Проверить настройки на фрагменте снимка (`Ctrl+Shift+P`) и применить их ко всему кадру.
- Сохранить проект с историей обработки и контрольными точками. При экспорте можно добавить рамку с параметрами съёмки.
- Подключить GraXpert, StarNet, ASTAP и инструменты RC-Astro. В Windows часть вычислений можно ускорить на видеокарте NVIDIA.

## Astrophotography stacking and processing

- Align and stack frames with outlier rejection and Drizzle.
- Check for motion blur, background gradients, noise and clipping.
- Correct the background, stretch the histogram, adjust curves and choose a color palette.
- Separate stars from the background, create masks and retouch images.
- Find sky coordinates with astrometric plate solving.
- Preview settings on a selected area (`Ctrl+Shift+P`) before applying them to the entire image.
- Save projects with processing history and checkpoints. Optionally add a border with capture details on export.
- Connect GraXpert, StarNet, ASTAP and RC-Astro tools. Selected operations support NVIDIA GPU acceleration on Windows.

## Язык интерфейса / Interface language

Выберите язык в настройках и перезапустите Astra. В версии 2.1.2 к русскому и английскому добавились ещё девять языков.

Choose a language in Settings and restart Astra. Version 2.1.2 adds nine languages alongside Russian and English.

## Обратная связь / Feedback

- Автор в Telegram / Contact: [@yazdes4](https://t.me/yazdes4)
- Беседа сообщества / Community chat: [@astrochat123](https://t.me/astrochat123)

## Запуск из исходников в Windows / Running from source on Windows

Установите Python 3.12 x64, выполните scripts/install.bat, затем scripts/start.bat.

Install Python 3.12 x64, run scripts/install.bat, then scripts/start.bat. Prebuilt installer and portable downloads are linked above.
