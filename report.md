# Лабораторна робота № 1. Git How To

Дисципліна «Конструювання програмного забезпечення».
Виконав студент групи ІПЗ-3.01 Сулига Дмитро.

## Що виконано

Курс [githowto.com/uk](https://githowto.com/uk) пройдено повністю:

- **Частина I. Основи Git**, уроки 1–29 і бонусний урок «Псевдоніми»;
- **Частина II. Декілька репозиторіїв**, уроки 30–42.

Урок 0 «Підготовка» зводиться до створення теки `repositories`, у якій далі
створюються репозиторії `work`, `home`, `work.git` і `network_work`.
Уроки 6 «Індексація та коміт» і 26 «rebase проти merge» теоретичні, команд для
виконання в них немає, тому окремих знімків до них немає.

Усі команди виконувались у терміналі Linux (bash), git 2.43. На кожному знімку
підписано номер і назву уроку, а запрошення командного рядка показує поточну
теку (`work$`, `home$`, `repositories$`). Для звичного вигляду історії в уроці 9
налаштовано `format.pretty` і `log.date`, тому `git log` далі виводить коміти в
один рядок.

## Знімки за уроками

| Урок | Назва | Що зроблено | Знімок |
|---|---|---|---|
| 1 | Фінальні приготування | Глобальні налаштування git: ім'я, email, гілка main, обробка кінців рядків | [01_more_setup.png](screenshots/01_more_setup.png) |
| 2 | Створення проєкту | Тека work, файл hello.html, git init, перший коміт | [02_create_a_project.png](screenshots/02_create_a_project.png) |
| 3 | Перевірка стану | git status на чистому репозиторії | [03_checking_status.png](screenshots/03_checking_status.png) |
| 4 | Внесення змін | Зміна hello.html, файл у стані modified | [04_making_changes.png](screenshots/04_making_changes.png) |
| 5 | Індексація змін | git add, зміна в індексі | [05_staging_changes.png](screenshots/05_staging_changes.png) |
| 7 | Коміт змін | Коміт через редактор (git commit без -m) | [07_committing_changes.png](screenshots/07_committing_changes.png) |
| 8 | Зміни, а не файли | Git зберігає зміни, а не файли: у коміт пішла тільки проіндексована версія | [08_changes_not_files.png](screenshots/08_changes_not_files.png) |
| 9 | Історія проєкту | Різні формати git log, налаштування format.pretty і log.date | [09_history.png](screenshots/09_history.png) |
| бонус | Псевдоніми (бонус) | Псевдоніми co, ci, st, br, hist, type, dump | [00_aliases.png](screenshots/00_aliases.png) |
| 10 | Отримання старих версій | Перехід на перший коміт (detached HEAD) і повернення на main | [10_getting_old_versions.png](screenshots/10_getting_old_versions.png) |
| 11 | Створення тегів версій | Теги v1 і v1-beta, перехід за тегами | [11_tagging_versions.png](screenshots/11_tagging_versions.png) |
| 12 | Скасування локальних змін (до індексації) | git restore для неіндексованої зміни | [12_undoing_local_changes.png](screenshots/12_undoing_local_changes.png) |
| 13 | Скасування проіндексованих змін (перед комітом) | git restore --staged і git restore | [13_undoing_staged_changes.png](screenshots/13_undoing_staged_changes.png) |
| 14 | Скасування комітів | git revert HEAD для відміни закоміченої зміни | [14_undoing_committed_changes.png](screenshots/14_undoing_committed_changes.png) |
| 15 | Видалення комітів з гілки | Тег oops і git reset --hard v1 | [15_removing_commits_from_a_branch.png](screenshots/15_removing_commits_from_a_branch.png) |
| 16 | Видалення тегу oops | git tag -d oops, коміти зникли з історії | [16_remove_the_oops_tag.png](screenshots/16_remove_the_oops_tag.png) |
| 17 | Внесення змін до комітів | git commit --amend | [17_amending_commits.png](screenshots/17_amending_commits.png) |
| 18 | Створення гілки | Гілка style, style.css і підключення стилю | [18_creating_a_branch.png](screenshots/18_creating_a_branch.png) |
| 19 | Перемикання гілок | Перемикання між main і style | [19_navigating_branches.png](screenshots/19_navigating_branches.png) |
| 20 | Переміщення файлів | Перейменування hello.html на index.html, git mv style.css css/style.css | [20_moving_files.png](screenshots/20_moving_files.png) |
| 21 | Зміни в гілці main | README у гілці main | [21_changes_in_master.png](screenshots/21_changes_in_master.png) |
| 22 | Перегляд розбіжних гілок | git log --all --graph, розбіжні гілки | [22_viewing_diverging_branches.png](screenshots/22_viewing_diverging_branches.png) |
| 23 | Злиття | Злиття main у style | [23_merging.png](screenshots/23_merging.png) |
| 24 | Створення конфлікту | Зміна hello.html у main для конфлікту | [24_creating_a_conflict.png](screenshots/24_creating_a_conflict.png) |
| 25 | Вирішення конфліктів | Конфлікт злиття, git merge --abort, ручне вирішення | [25_resolving_conflicts.png](screenshots/25_resolving_conflicts.png) |
| 27 | Відкочування гілки style | git reset --hard HEAD~2 у гілці style | [27_resetting_the_style_branch.png](screenshots/27_resetting_the_style_branch.png) |
| 28 | Перебазування | git rebase main з конфліктом і git rebase --continue | [28_rebasing.png](screenshots/28_rebasing.png) |
| 29 | Злиття в гілку main | Злиття style у main (fast-forward) | [29_merging_back_to_master.png](screenshots/29_merging_back_to_master.png) |
| 30 | Клонування репозиторіїв | git clone work home | [30_cloning_repositories.png](screenshots/30_cloning_repositories.png) |
| 31 | Перегляд клонованого репозиторія | Перегляд клону | [31_review_the_cloned_repository.png](screenshots/31_review_the_cloned_repository.png) |
| 32 | Що таке origin? | git remote, git remote show origin | [32_what_is_origin.png](screenshots/32_what_is_origin.png) |
| 33 | Віддалені гілки | git branch -a, віддалені гілки | [33_remote_branches.png](screenshots/33_remote_branches.png) |
| 34 | Зміна оригінального репозиторія | Новий коміт в оригінальному репозиторії work | [34_change_the_original_repository.png](screenshots/34_change_the_original_repository.png) |
| 35 | Підтягування змін | git fetch у home | [35_fetching_changes.png](screenshots/35_fetching_changes.png) |
| 36 | Злиття підтягнутих змін | git merge origin/main, git pull | [36_merging_pulled_changes.png](screenshots/36_merging_pulled_changes.png) |
| 37 | Додавання гілки відстеження | Локальна гілка style, що відстежує origin/style | [37_adding_a_tracking_branch.png](screenshots/37_adding_a_tracking_branch.png) |
| 38 | Чисті репозиторії | Чистий репозиторій work.git | [38_bare_repositories.png](screenshots/38_bare_repositories.png) |
| 39 | Додавання віддаленого репозиторія | Віддалений репозиторій shared у work | [39_adding_a_remote_repository.png](screenshots/39_adding_a_remote_repository.png) |
| 40 | Відправка змін | git push shared main | [40_pushing_a_change.png](screenshots/40_pushing_a_change.png) |
| 41 | Підтягування спільних змін | git pull shared main у home | [41_pulling_shared_changes.png](screenshots/41_pulling_shared_changes.png) |
| 42 | Розміщення ваших Git репозиторіїв (другий термінал) | git daemon і клонування через git:// | [42_hosting_your_git_repositories.png](screenshots/42_hosting_your_git_repositories.png) |
| 42 | Розміщення ваших Git репозиторіїв (сервер) | Вивід git daemon у першому терміналі | [42_hosting_daemon.png](screenshots/42_hosting_daemon.png) |

## Що було цікаво або незрозуміло

1. **Урок 8.** Найкорисніший урок частини I. Після `git add` я ще раз змінив файл, і в
   коміт пішла лише перша версія, а друга залишилась у робочій теці. Тепер зрозуміло,
   навіщо індекс, і що `git add` фіксує стан файлу на момент виклику.
2. **Уроки 10 і 11.** Після `git checkout <хеш>` git попереджає про стан detached HEAD.
   Спочатку це лякає, але насправді це просто перегляд старої версії, а повернутись
   можна через `git switch main`.
3. **Уроки 12–16.** Різниця між `restore`, `revert` і `reset`. `revert` створює новий
   коміт і історія не губиться, а `reset --hard` переносить гілку назад, і коміти
   залишаються доступними тільки через тег (`oops`) або reflog.
4. **Урок 25.** У конфлікті git сам зрозумів, що `hello.html` у гілці `style` вже
   перейменовано на `index.html`, і показав конфлікт саме в `index.html`
   (позначки `HEAD:index.html` і `main:hello.html`).
5. **Урок 28.** Під час `git rebase main` конфлікт виник на другому коміті з трьох і
   був у файлі `hello.html`, а не в `index.html`, як при злитті. Rebase переносить коміти
   по одному, і на тому кроці файл ще не був перейменований. Після виправлення
   `hello.html` і `git rebase --continue` третій коміт застосувався без конфлікту.
6. **Урок 41.** Команда `git branch --track shared main` створює локальну гілку з
   назвою `shared`, яка відстежує локальну `main`. Назва збігається з назвою
   віддаленого репозиторію, через це спочатку було незрозуміло, що саме створюється.
7. **Урок 42.** `git daemon` треба запускати в одному терміналі, а клонувати з іншого.
   На першому знімку видно запит `upload-pack` від клієнта.

## Враження

Курс короткий і практичний: кожна команда одразу виконується на маленькому
проєкті з одним HTML-файлом, тому видно, що змінилось після кожного кроку. Раніше
я користувався в основному `add`, `commit`, `push` і `pull`, а тепер краще розумію
індекс, теги, різницю між merge і rebase та роботу з кількома віддаленими
репозиторіями. Найскладнішою була частина з конфліктами, особливо під час rebase.
