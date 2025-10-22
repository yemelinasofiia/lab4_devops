
# ЛР4 — Простий сайт (Git + GitHub)

Лабораторна робота №4: **встановлення та налаштування Git, створення репозиторію, робота з гілками, публікація на GitHub**.

## Структура
```
website/        # Веб-сторінка (index.html)
screenshots/    
.gitignore
README.md       #Звіт
```

## Швидкий старт
1. У Відкритому терміналі (Git Bash / PowerShell) у теці цього проєкту.
2. Налаштуйте Git (один раз на ПК):
   ```bash
   git config --global user.name "Ємеліна Софія Павлівна"
   git config --global user.email "sofa890666@gmail.com"
   ```
3. Ініціалізую репозиторій і зроблю перший коміт:
   ```bash
   git init
   git add .
   git commit -m "Initial commit: website + report template"
   ```
4. Створію гілку для змін списку мов:
   ```bash
   git branch feature/languages
   git checkout feature/languages
   ```
   Редагую гілку `website/index.html` (секція «Мови програмування»), потім:
   ```bash
   git add website/index.html
   git commit -m "feat: update languages list"
   ```
5. Повертаюсь в основну гілку та зливаю зміни:
   ```bash
   git checkout master  # або main, якщо так названа
   git merge feature/languages
   ```
6. Створюю репозиторій на GitHub і додаю віддалене джерело:
   ```bash
   git remote add origin https://github.com/yemelinasofiia/lab4_devops.git
   git push -u origin master  # або main
   ```
7. Видаляю зайву гілку **на сервері GitHub** (через вкладку *Branches*), а локально:
   ```bash
   git branch -d feature/languages
   ```
