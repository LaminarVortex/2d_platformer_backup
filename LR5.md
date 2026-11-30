# Лабораторная работа № 5

**Тема:** Автоматическая компиляция WebGL игры в облаке и деплой на GitHub Pages

**Репозиторий:** https://github.com/LaminarVortex/ARPO_Lab1

---

## Шаг 1. Настройка Unity 6 для работы на GitHub Pages

В настройках проекта Unity (Project Settings -> Player -> WebGL -> Publishing Settings) был выбран формат сжатия и включена резервная декомпрессия для корректной работы игры на статическом хостинге без заголовков `Content-Encoding`.

![Настройки Publishing Settings в Unity](Docs/LR5_WebGL_Publishing_Settings.png)

## Шаг 2. Коммит изменений настроек

![Коммит изменений настроек](Docs/LR5_ProjectSettings_Commit.png)

## Шаг 3. Отправка изменений настроек на гитхаб

![Отправка изменений настроек на гитхаб](Docs/LR5_ProjectSettings_Push.png)

## Шаг 4. Обновление файла main.yml

![Обновление файла main.yml](Docs/LR5_Updating_main.yml.png)

## Шаг 5. Успешное прохождение пайплайна

После пуша изменений в ветку `main`, все задачи пайплайна (включая компиляцию, тесты, сборку Docker-образа и деплой) завершились успешно (зеленые галочки).

![Успешное прохождение пайплайна](Docs/LR5_Successfull_Pipeline.png)

## Шаг 6. Включение GitHub Pages в настройках репозитория

В настройках репозитория (Settings -> Pages) в качестве источника деплоя была выбрана ветка `gh-pages` (Folder: / root).

![Включение GitHub Pages](Docs/LR5_Enabling_Pages.png)

## Шаг 7. Успешное прохождение проверок сборки Docker-образа

![Успешное прохождение проверок сборки Docker-образа](Docs/LR5_Docker_Build_Successfull_Pass_Checks.png)

## Шаг 8. Проверка артефакта WebGL-Build

Артефакт `WebGL-Build` был успешно скачан. Внутри архива находятся настоящие скомпилированные файлы игры (index.html, файлы данных, wasm и js), а не пустые заглушки.

![Содержимое скачанного артефакта](Docs/LR5_Downloaded_Artifact.png)

## Шаг 9. Проверка ветки gh-pages

В репозитории появилась служебная ветка `gh-pages`, в которую был автоматически выгружен билд игры (index.html и папка Build).

![Содержимое ветки gh-pages](Docs/LR5_gh_pages_Branch.png)

## Шаг 10. Проверка работы игры на GitHub Pages

Игра успешно загружается и работает по ссылке GitHub Pages. Ошибки распаковки в консоли браузера отсутствуют благодаря включенному Decompression Fallback.

![Игра на GitHub Pages](Docs/LR5_Game_On_GitHub_Pages.png)

## Шаг 11. Проверка файлов игры в браузере

![Файлы игры в браузере](Docs/LR5_Files_In_Browser_Check.png)

## Шаг 12. Проверка пакета в GHCR

Docker-образ с игрой был успешно опубликован в GitHub Container Registry. В профиле доступны теги `latest` и хэш последнего коммита.

![Пакет в GHCR](Docs/LR5_GHCR_Package.png)

## Шаг 13. Локальный запуск Docker-образа

Docker-образ был успешно запущен локально командой `docker run -d -p 8080:80 ghcr.io/laminarvortex/arpo_lab1:latest`. Игра доступна по адресу `http://localhost:8080`.

![Запущенный Docker-контейнер](Docs/LR5_Docker_Run_Local.png)

## Шаг 14. Проверка работы игры при локальном запуске

![Проверка работы игры при локальном запуске](Docs/LR5_Docker_Local_Start_Check.png)