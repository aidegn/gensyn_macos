## 🍎 Гайд по установке проекта Gensyn rl-swarm на MacOS с Apple Silicon

**Проект:** [https://github.com/gensyn-ai/rl-swarm](https://github.com/gensyn-ai/rl-swarm)  
**Требования:** Python >=3.10,<=3.13 (рекомендуется Python 3.12.11)

---

## ПРЕИМУЩЕСТВА MAC НА APPLE SILICON ДЛЯ МАШИННОГО ОБУЧЕНИЯ

Mac на базе процессоров Apple Silicon (M1, M2, M3 и M4) обладает уникальной архитектурой с **Unified Memory** (единой памятью), которая объединяет память CPU и GPU в единое адресное пространство. Это позволяет:

- ✅ Запускать модели машинного обучения локально на высоком уровне производительности
- ✅ Использовать всю доступную оперативную память для обучения моделей
- ✅ Избежать копирования данных между CPU и GPU, что значительно ускоряет работу
- ✅ Эффективно работать с большими моделями даже без выделенной видеокарты
- ✅ Получать отличную производительность при обучении и инференсе моделей

Благодаря Unified Memory, Mac на Apple Silicon может конкурировать с системами на базе NVIDIA GPU при работе с машинным обучением, особенно для моделей среднего размера, которые помещаются в доступную оперативную память.

В отличие от Windows, Mac имеет свой собственный полнофункциональный терминал (на базе Unix/Linux), который позволяет эффективно работать как на профессиональных Linux системах. Это означает:

- Нативная поддержка всех стандартных Unix-команд и инструментов
- Возможность использования мощных инструментов командной строки (tmux, vim, git и др.)
- Полная совместимость с Linux-окружением и скриптами
- Удобная работа с пакетными менеджерами (Homebrew, pip и др.)
- Профессиональная среда разработки без необходимости эмуляции или виртуализации

Это делает Mac идеальной платформой для разработки и запуска проектов машинного обучения, особенно тех, которые изначально разработаны для Linux-окружения.

---

## 1. ПРОВЕРКА ТЕКУЩЕЙ ВЕРСИИ PYTHON

```bash
python3 --version
```

Если версия не 3.12.11, переходите к следующему шагу.

---

## 2. УСТАНОВКА PYTHON 3.12.11 ЧЕРЕЗ HOMEBREW

Сначала проверьте, установлен ли Homebrew:

```bash
brew --version
```

Если Homebrew не установлен, установите его:

```bash
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
```

После установки Homebrew добавьте его в PATH (если нужно):

```bash
echo 'eval "$(/opt/homebrew/bin/brew shellenv)"' >> ~/.zprofile
eval "$(/opt/homebrew/bin/brew shellenv)"
```

Проверьте установку:

```bash
brew --version
```

Теперь установите Python 3.12.11:

```bash
brew install python@3.12
```

Проверьте установку:

```bash
python3.12 --version
```

Если команда `python3.12` не найдена, используйте полный путь:

```bash
/opt/homebrew/bin/python3.12 --version
```

---

## 3. ПЕРЕКЛЮЧЕНИЕ НА ПРАВИЛЬНУЮ ВЕРСИЮ PYTHON

Если системный `python3` указывает на другую версию, используйте `python3.12` напрямую:

```bash
python3.12 --version
```

Или добавьте в PATH (опционально, для удобства):

```bash
echo 'export PATH="/opt/homebrew/bin:$PATH"' >> ~/.zshrc
source ~/.zshrc
```

Проверьте:

```bash
python3.12 --version
```

---

## 4. СОЗДАНИЕ РАБОЧЕЙ ПАПКИ И КЛОНИРОВАНИЕ ПРОЕКТА

```bash
cd ~
git clone https://github.com/gensyn-ai/rl-swarm.git rl-swarm
cd rl-swarm
```

---

## 5. СОЗДАНИЕ ВИРТУАЛЬНОГО ОКРУЖЕНИЯ С PYTHON 3.12.11

Создайте виртуальное окружение, используя Python 3.12.11:

```bash
python3.12 -m venv venv
```

Если `python3.12` не найден, используйте полный путь:

```bash
/opt/homebrew/bin/python3.12 -m venv venv
```

Проверьте версию Python в виртуальном окружении:

```bash
source venv/bin/activate
python --version
```

Должно показать: `Python 3.12.11`

---

## 6. АКТИВАЦИЯ ВИРТУАЛЬНОГО ОКРУЖЕНИЯ

```bash
source venv/bin/activate
```

После активации в начале строки терминала появится `(venv)`.

---

## 7. ОБНОВЛЕНИЕ PIP

```bash
pip install --upgrade pip
```

---

## 8. УСТАНОВКА ЗАВИСИМОСТЕЙ ПРОЕКТА

Убедитесь, что виртуальное окружение активировано (в начале строки должно быть `(venv)`).

Установите зависимости для основного проекта:

```bash
pip install -r code_gen_exp/requirements.txt
```

Установка может занять несколько минут. Если возникнут ошибки, проверьте подключение к интернету и попробуйте снова.

Установите зависимости для веб-сервера (если нужен):

```bash
pip install -r web/requirements.txt
```

После установки проверьте, что зависимости установлены без ошибок:

```bash
pip check
```

---

## 9. ПРОВЕРКА УСТАНОВКИ

Проверьте, что все установлено корректно:

```bash
python --version
```

Для проверки установленных пакетов используйте одну из команд:

```bash
pip list
```

---

## 10. ЗАПУСК ПРОЕКТА

Убедитесь, что скрипт `run_rl_swarm.sh` имеет права на выполнение:

```bash
chmod +x run_rl_swarm.sh
```

Проверьте, что все необходимые директории созданы (скрипт создаст их автоматически, но можно проверить):

```bash
ls -la configs/
ls -la logs/
```

Если директории отсутствуют, скрипт создаст их при запуске.

Убедитесь, что виртуальное окружение активировано:

```bash
source venv/bin/activate
```

Для запуска используйте скрипт `run_rl_swarm.sh`:

```bash
./run_rl_swarm.sh
```

После запуска команды в браузере автоматически откроется окно авторизации, куда необходимо ввести свою почту, а затем ввести 6-значный код, который придет на эту почту.

**Рекомендуемый способ авторизации** - именно ввод почтового адреса, обычно с ним меньше всего проблем.

Или следуйте инструкциям в README.md проекта.

> ⚠️ **Важно:** Иногда требуется перезапустить скрипт `./run_rl_swarm.sh` несколько раз до тех пор, пока нода не соединится с сетью и начнет работу.

> ⚠️ **Важно:** Если запустить скрипт напрямую в терминале и нажать `Ctrl+C`, процесс завершится. Чтобы можно было без проблем продолжать работать на своем Mac и одновременно держать работающей ноду (процесс обучения), необходимо использовать tmux. Переходите к пункту 11 для настройки tmux, а затем запускайте проект внутри сессии tmux.

---

## 11. УСТАНОВКА И НАСТРОЙКА TMUX

**tmux** (terminal multiplexer) - это оконный менеджер для терминала, который позволяет запускать долгоживущие процессы (например, обучение моделей машинного обучения) в фоновом режиме. Это особенно важно для проекта rl-swarm, так как:

- Процесс обучения может работать часами или днями без перерыва
- Можно безопасно закрыть терминал или отключиться от SSH - процесс продолжит работу
- Удобно переключаться между несколькими задачами в одной сессии
- Можно отслеживать логи и состояние обучения в реальном времени
- Процессы не прерываются при разрыве соединения

Проверьте, установлен ли tmux:

```bash
tmux -V
```

Если tmux не установлен, установите его через Homebrew:

```bash
brew install tmux
```

Проверьте установку:

```bash
tmux -V
```

### Вспомогательные команды для работы с tmux:

```bash
# Создание новой сессии с именем gensyn
tmux new-session -d -s gensyn

# Переключение на сессию gensyn
tmux attach-session -t gensyn

# Список всех сессий
tmux list-sessions
```

---

## 12. ОПТИМИЗАЦИЯ СКРИПТА run_rl_swarm.sh ДЛЯ MAC

Для беспроблемной работы на Mac с Apple Silicon рекомендуется внести следующие правки в файл `run_rl_swarm.sh`. Эти изменения оптимизируют работу с PyTorch и Metal Performance Shaders, а также убирают интерактивные запросы для автоматического запуска.

Перейдите в директорию проекта:

```bash
cd ~/rl-swarm
```

Создайте резервную копию файла перед правками:

```bash
cp run_rl_swarm.sh run_rl_swarm.sh.backup
```

> ⚠️ **ВАЖНО:** Выполняйте команды в указанном порядке, так как каждая последующая команда зависит от предыдущей. Все команды используют поиск по содержимому, а не по номерам строк, что делает их безопасными при последовательном выполнении.

### 1. Добавьте переменную окружения для оптимизации работы PyTorch с Metal:

```bash
sed -i '' '/^export HUGGINGFACE_ACCESS_TOKEN="None"$/a\
export PYTORCH_MPS_HIGH_WATERMARK_RATIO=0.0
' run_rl_swarm.sh
```

### 2. Закомментируйте строку удаления modal credentials в функции cleanup:

```bash
sed -i '' 's|^    rm -r $ROOT_DIR/modal-login/temp-data/\*\.json|    #     rm -r $ROOT_DIR/modal-login/temp-data/*.json|' run_rl_swarm.sh
```

### 3. Удалите ВСЕ интерактивные запросы Hugging Face:

Используйте awk для точного удаления всего блока между ">> Done!" и ">> Good luck in the swarm!" (это самый надежный способ):

```bash
awk 'BEGIN {skip=0} /^echo_green ">> Done!"$/ {print; skip=1; next} /^echo_green ">> Good luck in the swarm!"$/ {skip=0; print; next} skip==0 {print}' run_rl_swarm.sh > run_rl_swarm.sh.tmp && mv run_rl_swarm.sh.tmp run_rl_swarm.sh
```

### 4. Добавьте автоматические значения вместо интерактивных запросов:

```bash
sed -i '' '/^echo_green ">> Done!"$/a\
\
# Use default model from config (no interactive prompts)\
HUGGINGFACE_ACCESS_TOKEN="None"\
echo_green ">> Using default model from config"\
echo_green ">> Hugging Face Hub integration disabled"\
\
' run_rl_swarm.sh
```

Проверьте, что правки применены корректно:

```bash
grep "PYTORCH_MPS_HIGH_WATERMARK_RATIO" run_rl_swarm.sh
grep "Hugging Face Hub integration disabled" run_rl_swarm.sh
```

Если что-то пошло не так, восстановите из резервной копии:

```bash
cp run_rl_swarm.sh.backup run_rl_swarm.sh
```

Эти правки желательны для беспроблемной работы на Mac с Apple Silicon, так как:

- `PYTORCH_MPS_HIGH_WATERMARK_RATIO=0.0` оптимизирует использование памяти GPU
- Отключение интерактивных запросов позволяет запускать скрипт в фоне через tmux
- Сохранение modal credentials предотвращает необходимость повторной авторизации

---

## ВАЖНЫЕ ЗАМЕЧАНИЯ

- Виртуальное окружение должно быть активировано перед установкой зависимостей
- Для деактивации виртуального окружения используйте: `deactivate`
- При обновлении проекта может потребоваться пересоздать виртуальное окружение:

```bash
rm -rf venv
python3.12 -m venv venv
source venv/bin/activate
```

---

## ПОЛЕЗНЫЕ КОМАНДЫ

### Проверка версии Python

```bash
python3 --version
python3.12 --version
```

### Проверка установленных версий Python через Homebrew

```bash
brew list | grep python
```

### Поиск Python 3.12 в системе

```bash
which python3.12
ls -la /opt/homebrew/bin/python3.12
```

### Проверка версии Python в виртуальном окружении

```bash
source venv/bin/activate
python --version
which python
```

### Деактивация виртуального окружения

```bash
deactivate
```

---

## УСТРАНЕНИЕ НЕПОЛАДОК

Если при запуске возникла ошибка `FileNotFoundError` или другие ошибки:

### 1. Проверьте логи в директории logs/:

```bash
tail -50 logs/runtime.log
tail -50 logs/yarn.log
```

### 2. Убедитесь, что все зависимости установлены корректно:

```bash
pip check
pip install -r code_gen_exp/requirements.txt --upgrade
```

### 3. Проверьте, что директории configs и logs существуют:

```bash
ls -la configs/
ls -la logs/
```

### 4. Если проблема сохраняется, попробуйте пересоздать виртуальное окружение:

```bash
deactivate
rm -rf venv
python3.12 -m venv venv
source venv/bin/activate
pip install --upgrade pip
pip install -r code_gen_exp/requirements.txt
```

### 5. Проверьте, что файл конфигурации существует:

```bash
ls -la configs/code-gen-swarm.yaml
```

Если файл отсутствует, скрипт должен создать его автоматически при первом запуске.

---

## 📞 Контакты и поддержка

Если у вас возникли вопросы или проблемы при установке, вы можете связаться с автором гайда:

<div align="center">

### 🔗 Связь с автором

[![X (Twitter)](https://img.shields.io/badge/X_(Twitter)-000000?style=for-the-badge&logo=x&logoColor=white)](https://x.com/ai_dgn)
[![Discord](https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white)](https://discord.com/users/ai_dgn)

**X (Twitter):** [@ai_dgn](https://x.com/ai_dgn)  
**Discord:** `ai_dgn`

</div>

---

## 📝 Лицензия

Этот гайд создан для проекта [rl-swarm](https://github.com/gensyn-ai/rl-swarm) от Gensyn.

---

**Удачной установки! 🚀**

