<div align="center">
  <img src="assets/logo.png" alt="gitctap!" width="420">
  <p>Push one Git branch to several remotes with one command.</p>
  <a href="#english">English</a> · <a href="#russian">Русский</a>
</div>

<a id="english"></a>

## What gitctap does

If you keep the same project on GitHub and Codeberg, run `gitctap push` instead of pushing to each remote by hand. Gitctap keeps the list of destinations and calls `git push` for each one. It works with GitLab, self-hosted forges and local bare repositories too.

Each remote gets its own result. If one rejects the push, the others keep what they received and the command exits with code 1. Gitctap doesn’t force-push, delete remote refs or create commits. The exclamation mark is part of the logo, not the command.

## Install

You need Git on your `PATH` and Python 3.8 or newer. Gitctap runs on Linux, macOS, WSL and Windows with no third-party runtime dependencies.

**Linux, macOS or WSL:**

```sh
git clone https://github.com/d1d2dopamine/Gitctap.git
cd Gitctap
bash install.sh
```

This installs to `~/.local/bin`. If that directory is not on your `PATH`, follow the installer’s prompt and open a new terminal. From the clone, `python3 -m pip install --user .` is another option.

**Windows (PowerShell):**

```powershell
git clone https://github.com/d1d2dopamine/Gitctap.git
cd Gitctap
powershell -ExecutionPolicy Bypass -File .\install.ps1
```

The installer copies the launcher to `%LOCALAPPDATA%\Programs\gitctap` and updates your user `PATH`. Open a new terminal afterwards. To run without installing, use `.\gitctap.cmd` from the clone. Check the installation with `gitctap --version`.

## Push to your first two remotes

From the local project you want to publish, run:

```sh
gitctap setup --no-push
gitctap push --dry-run
gitctap push
```

When `setup` asks, paste each existing repository’s SSH or HTTPS clone URL. Accept the suggested short name or enter your own, then submit an empty URL to finish. The dry run shows what Git would send; the last command publishes the current branch. Commit your changes with Git first if you want them included.

If the remote repositories don’t exist yet, preview creating them:

```sh
gitctap create my-project --on github --on codeberg --dry-run
```

Remove `--dry-run` when you’re ready. New repositories are private by default; add `--public` to change that. The command leaves them empty unless you explicitly add `--push` and already have a commit.

Git handles push credentials through SSH or its credential helper. To create a repository, gitctap uses a forge API token from an environment variable or an authenticated forge CLI, or prompts for one without echoing it. Gitctap doesn’t save that token. Set `GITCTAP_DISABLE_CLI=1` to skip forge CLIs.

## Useful commands

| Command | What it does |
| --- | --- |
| `gitctap status` | Shows where each remote stands relative to the branch. Add `--fetch` for fresh counts, or `--offline` to use only local refs. |
| `gitctap check` | Checks the local setup and remote reachability without publishing. `--offline` skips network checks. |
| `gitctap list` | Lists configured destinations and flags mismatched Git remotes. |
| `gitctap add <name> [url]` | Adds another destination. |
| `gitctap remove <name>` | Forgets a destination without touching the remote repository. Use `--keep-remote` to leave the local Git remote alone. |
| `gitctap push --only github` | Pushes to one destination. Use `--skip <name>` to leave a destination out, or `--tags` to include tags. |

Use `gitctap -C <path>` before a subcommand to work on a different project. Settings live outside the repository at `~/.config/gitctap/projects/` by default; Git remotes still work without gitctap.

[Command reference](docs/COMMANDS.md) · [Configuration](docs/CONFIG.md) · [Safety](docs/SAFETY.md)

<a id="russian"></a>

## Что делает gitctap

Если один проект лежит на GitHub и Codeberg, вместо двух отдельных пушей можно запустить `gitctap push`. Утилита хранит список адресов и вызывает `git push` для каждого. Подойдут и GitLab, и свой Git-сервер, и bare-репозиторий на диске.

Результат виден отдельно по каждой площадке. Если одна отклонит push, остальные сохранят полученные коммиты, а команда завершится с кодом 1. Gitctap не делает force push, не удаляет удалённые ветки или теги и не создаёт коммиты.

## Установка

Нужны Git в `PATH` и Python 3.8 или новее. Сторонних зависимостей для запуска нет.

**Linux, macOS или WSL:**

```sh
git clone https://github.com/d1d2dopamine/Gitctap.git
cd Gitctap
bash install.sh
```

Утилита установится в `~/.local/bin`. Если этой папки нет в `PATH`, установщик покажет, какую строку добавить в настройки оболочки. Затем откройте новый терминал. В папке с клоном также работает `python3 -m pip install --user .`.

**Windows (PowerShell):**

```powershell
git clone https://github.com/d1d2dopamine/Gitctap.git
cd Gitctap
powershell -ExecutionPolicy Bypass -File .\install.ps1
```

Установщик скопирует файлы в `%LOCALAPPDATA%\Programs\gitctap` и добавит папку в пользовательский `PATH`. После этого откройте новый терминал. Без установки можно запустить `.\gitctap.cmd` из папки с клоном. Проверка установки: `gitctap --version`.

## Первый push на несколько площадок

В папке проекта выполните:

```sh
gitctap setup --no-push
gitctap push --dry-run
gitctap push
```

В `setup` по очереди укажите SSH- или HTTPS-адреса уже созданных репозиториев и короткие имена площадок. Чтобы закончить, оставьте следующий адрес пустым. Вторая команда показывает, что Git отправил бы, а последняя публикует текущую ветку. Чтобы новые изменения попали в неё, сначала сделайте коммит.

Если удалённых репозиториев ещё нет, начните с предварительного просмотра:

```sh
gitctap create my-project --on github --on codeberg --dry-run
```

Когда всё готово, уберите `--dry-run`. По умолчанию репозитории создаются приватными; для публичных добавьте `--public`. Без `--push` команда `create` не публикует коммиты. Для push авторизацией управляет Git. Для создания репозиториев gitctap берёт API-токен из переменной окружения или авторизованной CLI площадки либо запрашивает его скрытым вводом. Утилита этот токен не сохраняет.

`gitctap status` показывает состояние площадок, `gitctap check` проверяет настройки, а `gitctap list` выводит адреса. Для выборочного push используйте `--only` или `--skip`; теги отправляются с `--tags`. Настройки хранятся отдельно от проекта, по умолчанию в `~/.config/gitctap/projects/`. Обычные Git-remotes работают и без gitctap.

[Справочник команд](docs/COMMANDS.md) · [Настройки](docs/CONFIG.md) · [Безопасность](docs/SAFETY.md)

## Development / Разработка

For the source map and quick checks, see [the project guide](AGENTS.md). Карта проекта и быстрые проверки также описаны в этом файле.

```sh
python3 -m unittest discover -s tests -v
```

Tests use local bare repositories. / Тесты используют локальные bare-репозитории.

[Changelog](CHANGELOG.md) · [MIT License](LICENSE)
