# Как пропатчить Antigravity — коротко

Нужны **Python 3.8+** и **Git**. Всё делается в PowerShell.

## 1. Скачать патчер

```powershell
git clone https://github.com/QNIX-Dev/eligibility-antigravity-patcher.git
cd eligibility-antigravity-patcher
```

## 2. Пропатчить CLI

Закрой Antigravity CLI (если запущен), затем:

```powershell
python manager.py patch cli
```

Ожидаемый вывод:

```
=== Antigravity CLI (cli) ===
  [ok] CLI patched (eligibility screen off (x64) @ file 0x...)
```

## 3. Проверить / откатить

```powershell
python manager.py status        # показать статус всех целей
python manager.py restore cli   # вернуть оригинальный agy.exe из бэкапа
```

## Если стоит в нестандартном месте

```powershell
python manager.py --path-cli "D:\путь\до\agy.exe" patch cli
```

## Другие цели (если установлены)

```powershell
python manager.py patch manager    # Antigravity Manager
python manager.py patch ide        # Antigravity IDE
python manager.py patch extension  # расширение
python manager.py patch            # всё найденное сразу
```

## Важно

- После **каждого обновления** Antigravity патч слетает — просто повтори `python manager.py patch cli`.
- Оригинал сохраняется рядом как `agy.exe.agybak`.
- Патч отключает только **локальную** проверку доступности; доступ к моделям всё равно решает сервер.
