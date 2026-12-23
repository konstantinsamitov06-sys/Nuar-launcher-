# NUAR Mobile Launcher

Лаунчер для **NUAR Mobile** (CRMP / Black Russia style) на Kotlin.

## Возможности
- Splash + экран загрузки при запуске игры
- Ник в формате `Ivan_Ivanov`
- Авторизация / гость
- Список серверов + пинг
- Настройки графики
- Античит
- Поддержка 32-bit и 64-bit устройств

---

## Сборка APK **БЕЗ ПК** (с телефона)

### 1. Создай репозиторий на GitHub
1. Открой [github.com](https://github.com) в браузере телефона
2. Войди / зарегистрируйся
3. Нажми **+** → **New repository**
4. Название: `NUAR_Launcher`
5. **Create repository**

### 2. Залей проект
**Вариант А — через приложение GitHub:**
- Скачай приложение **GitHub** или **Working Copy** / **MGit**
- Залей все файлы из папки `NUAR_Launcher` в репозиторий

**Вариант Б — через сайт:**
1. На странице репозитория нажми **uploading an existing file**
2. Залей все файлы и папки из архива (можно по частям)
3. Важно: должна быть папка `.github/workflows/build.yml`

### 3. Запусти сборку
1. В репозитории открой вкладку **Actions**
2. Слева выбери **Build APK**
3. Нажми **Run workflow** → **Run workflow**
4. Подожди 3–6 минут (зелёная галочка)

### 4. Скачай APK
1. Открой завершённый workflow (зелёный)
2. Внизу в **Artifacts** скачай **NUAR-Launcher-APK**
3. Распакуй zip → установи `app-debug.apk` на телефон  
   (разреши установку из неизвестных источников)

---

## Сборка на ПК (Android Studio)
1. Открой папку проекта в Android Studio
2. Build → Build Bundle(s) / APK(s) → Build APK(s)
3. APK: `app/build/outputs/apk/debug/app-debug.apk`

## Настройка под себя
| Файл | Что менять |
|------|------------|
| `Anticheat.kt` | `GAME_PACKAGE` — package клиента |
| `strings.xml` | Discord / новости |
| `ServerRepository.kt` | IP серверов |

minSdk 24 · targetSdk 34 · Kotlin · 32/64-bit
