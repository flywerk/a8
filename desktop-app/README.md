# Flywerk Automation

Десктопное приложение на Python (PyQt6) с тремя независимыми вкладками:

1. **PagesAutoclick** — автокликер: задержка перед стартом, количество кликов, задержка между кликами.
2. **OpenChannels** — подключается к Chrome по протоколу CDP (порт 9222), читает все ссылки MAX со страницы каталога через JavaScript и открывает каждую в новой вкладке через `Target.createTarget`. Никакого pyautogui, никакого буфера обмена.
3. **Progress** — четыре прогресс-бара: Кредит (500 000), Компьютер (300 000), Квартира (1 000 000), Общий (1 800 000). Кнопка «Добавить» прибавляет введённую сумму к выбранной цели. «Отменить» откатывает последнее добавление. **Прогресс сохраняется автоматически между запусками.**

Окно без системной рамки, со своим заголовком, перетаскиванием и растягиванием за края.

---

## 1. Запуск из исходников (для разработки)

```bash
# Создать и активировать виртуальное окружение
python -m venv .venv
# Windows:
.venv\Scripts\activate
# macOS / Linux:
source .venv/bin/activate

# Установить зависимости
pip install -r requirements.txt

# Запустить
python main.py
```

---

## 2. Как пользоваться OpenChannels

### Шаг 1 — Один раз: создай ярлык Chrome с двумя флагами

Программа подключается к Chrome через порт 9222 и выполняет JavaScript в открытой
вкладке. Для этого Chrome нужно запустить с **двумя** дополнительными флагами.

1. Найди ярлык Google Chrome на рабочем столе или в меню «Пуск».
2. Правая кнопка → **Свойства** → поле **Объект**.
3. В конце строки (после закрывающей кавычки) добавь пробел и **оба флага**:
   ```
   --remote-debugging-port=9222 --remote-allow-origins=*
   ```
   Пример готовой строки:
   ```
   "C:\Program Files\Google\Chrome\Application\chrome.exe" --remote-debugging-port=9222 --remote-allow-origins=*
   ```
4. Нажми **ОК**. Теперь запускай Chrome именно через этот ярлык.

> **Зачем два флага?**
> - `--remote-debugging-port=9222` — открывает порт для подключения программы.
> - `--remote-allow-origins=*` — разрешает подключение по WebSocket (требуется
>   начиная с Chrome 94 для безопасности).
>
> Этот ярлык открывает обычный Chrome — разница только в том, что наша программа
> сможет к нему подключиться. Никакой опасности нет.

### Шаг 2 — Каждый раз

1. Запусти Chrome **через ярлык с портом** (из шага 1).
2. Открой страницу с каталогом каналов, например:
   `https://maxstat.ru/catalog?limit=100&category_id=1`
   Дождись полной загрузки таблицы (видны столбцы «Канал», «Ссылка» с надписями MAX).
3. В приложении перейди на вкладку **OpenChannels** и задай параметры:
   - **Задержка перед стартом (сек)** — можно поставить 0, программа не требует
     фокуса Chrome.
   - **Количество каналов** — сколько ссылок MAX открыть.
   - **Задержка между действиями (мс)** — пауза между открытием вкладок.
4. Нажми **START**. Программа сама:
   - Подключится к Chrome на порту 9222.
   - Найдёт вкладку с maxstat.ru и прочитает все ссылки MAX через JavaScript.
   - Откроет каждую ссылку в новой вкладке Chrome.
5. **CANCEL** останавливает выполнение в любой момент.

> **Важно про автокликер (PagesAutoclick):** библиотека `pyautogui` управляет настоящей мышью. Резкий перевод курсора в верхний левый угол экрана прерывает работу («failsafe»).

---

## 3. Сборка `.exe` для Windows через GitHub Actions

> Этот способ не требует ничего устанавливать локально — GitHub соберёт exe сам на своём Windows-сервере.

### Шаг 1. Создать репозиторий на GitHub

1. Зайди на [github.com](https://github.com) → **New repository**.
2. Назови репозиторий (например `flywerk-automation`), сделай **Private** или **Public** — как хочешь. **Без** `README` и `.gitignore` (они уже есть в проекте).
3. Нажми **Create repository**. GitHub покажет инструкцию с командами — скопируй SSH или HTTPS URL.

### Шаг 2. Запушить проект

Открой терминал в папке `desktop-app/` (или на уровень выше, если там всё лежит) и выполни:

```bash
git init
git add .
git commit -m "Initial commit: Flywerk Automation"
git branch -M main
git remote add origin https://github.com/<твой-username>/<repo-name>.git
git push -u origin main
```

### Шаг 3. Убедиться, что workflow лежит в репозитории

Файл `.github/workflows/build.yml` уже создан в проекте. Проверь, что он попал в репо:

```bash
git status
# Должна быть строка: .github/workflows/build.yml
```

Если нет — сделай коммит:

```bash
git add .github/
git commit -m "Add GitHub Actions workflow"
git push
```

### Шаг 4. Запустить сборку вручную

1. Перейди на GitHub → свой репозиторий → вкладка **Actions**.
2. Слева в списке нажми **Build Windows EXE**.
3. Справа нажми кнопку **Run workflow** → **Run workflow** (зелёная).
4. Прогон займёт 3–5 минут. После завершения нажми на него → внизу раздел **Artifacts** → скачай **FlywerkAutomation-windows**.
5. Внутри архива лежит `FlywerkAutomation.exe`.

### Автоматическая сборка при каждом релизе

Сборка также запускается автоматически при пуше тега `v*`:

```bash
git tag v1.0.0
git push --tags
```

---

## 4. Содержимое workflow (справка)

Файл `.github/workflows/build.yml` уже настроен правильно:

```yaml
name: Build Windows EXE

on:
  push:
    tags: ['v*']
  workflow_dispatch:

jobs:
  build:
    runs-on: windows-latest
    defaults:
      run:
        working-directory: desktop-app   # ← ключевой параметр
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-python@v5
        with:
          python-version: '3.12'
      - name: Install dependencies
        run: |
          python -m pip install --upgrade pip
          pip install -r requirements.txt
          pip install pyinstaller
      - name: Build executable
        run: pyinstaller build.spec --clean --noconfirm
      - name: Upload artifact
        uses: actions/upload-artifact@v4
        with:
          name: FlywerkAutomation-windows
          path: desktop-app/dist/FlywerkAutomation.exe
```

Параметр `working-directory: desktop-app` гарантирует, что `pyinstaller` видит `build.spec`, `main.py` и `app.ico` в нужной папке.

---

## 5. Структура проекта

```
desktop-app/
├── main.py             # вся логика и UI
├── requirements.txt    # зависимости
├── build.spec          # PyInstaller конфиг
├── app.ico             # иконка (встраивается в exe)
├── .gitignore
└── README.md

.github/
└── workflows/
    └── build.yml       # GitHub Actions: сборка exe на Windows
```

---

## 6. Где хранится сохранённый прогресс

Вкладка Progress сохраняет данные через QSettings:

- **Windows:** реестр `HKEY_CURRENT_USER\Software\Flywerk\FlywerkAutomation`
- **Linux / macOS:** файл `~/.config/Flywerk/FlywerkAutomation.conf`

Для полного сброса — удали ветку реестра или конфиг-файл.
