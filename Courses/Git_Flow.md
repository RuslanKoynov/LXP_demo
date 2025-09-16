---
title: Основы Git Flow для команд
author: Ruslan V. Koynov
duration: 3 часа
tags:
  - dev
  - tools
  - beginner
prerequisites: [[Git для начинающих]]
status: draft
---
![https://nvie.com/img/git-model@2x.png](https://nvie.com/img/git-model@2x.png)

**Уровень:** Начинающий / Продолжающий  
**Продолжительность:** ~ 3 часа  
**Необходимые знания:** Базовое понимание Git (коммиты, ветки, пулл-реквесты).

---
## Оглавление

1. [[#Введение Зачем нужен процесс?]]
2. [[#Обзор Git Flow]]
3. [[#Основные ветки main и develop]]
4. [[#Вспомогательные ветки feature, release, hotfix]]
5. [[#Типичный рабочий процесс на примере]]
6. [[#Альтернативы GitHub Flow, Trunk-Based Development]]
7. [[#Правила хорошего тона]]
8. [[#Практическое задание]]

---

## Введение: Зачем нужен процесс?

Работа в команде без согласованного процесса — это хаос. Git Flow решает ключевые проблемы:

- **Параллельная разработка:** Несколько человек могут работать над разными функциями одновременно, не мешая друг другу.
- **Контроль качества:** Код попадает в основную ветку только после ревью (пулл-реквест) и тестирования.
- **Стабильность:** В основной ветке (`main`) всегда находится проверенный, стабильный код, готовый к выпуску.
- **Управление выпусками:** Четкое разделение между разработкой новых функций, подготовкой релиза и исправлением критических багов.

**Git Flow — это не инструмент, а соглашение о порядке работы с ветками в Git.**

---

## Обзор Git Flow

Классическая модель Git Flow, предложенная Винсентом Дриссеном (Vincent Driessen), основана на двух главных ветках и трех типах вспомогательных веток с ограниченным сроком жизни.

### Схема ветвления

text

                                main
                                 |
                                v1.0
                                 |
                                 |
                develop -------->--------->
                /   |   \
               /    |    \
              /     |     \
             /      |      \
            /       |       \
        feature/  release/  hotfix/
         login     v1.1      critical-bug

---

## Основные ветки: main и develop

### Ветка `main` (или `master`)

- **Назначение:** Содержит **историю выпусков производства (production)**.
    
- **Правила:**
    - Код в этой ветке всегда должен быть **стабильным** и **готовым к развертыванию**.
    - Коммиты в `main` происходят **только** через слияние (merge) из `release`- или `hotfix`-веток.
    - Каждый коммит в `main` должен быть помечен **тегом** с номером версии (например, `v1.0.1`).
        

### Ветка `develop`

- **Назначение:** Содержит **актуальную историю разработки**. Это "кухня", где готовится следующий релиз.
    
- **Правила:**
    - Код здесь должен быть **протестирован** и **отлажен**.
    - Все новые функции вливаются в `develop` после завершения.
    - Когда код в `develop` готов к новому релизу, от него ответвляется `release`-ветка.

---

## Вспомогательные ветки: feature, release, hotfix

### 1. Ветки `feature/*`

Создаются для разработки **новых функций**.

- **Ответвляются от:** `develop`
- **Вливаются в:** `develop`
- **Правила именования:** `feature/login-page`, `feature/user-settings`

**Рабочий процесс:**

```bash
# Создание ветки для новой функции
git checkout develop
git pull origin develop
git checkout -b feature/user-auth

# Работа, коммиты...
git add .
git commit -m "Add user login functionality"

# Завершение функции: сливаем в develop
git checkout develop
git pull origin develop # Всегда обновляемся!
git merge --no-ff feature/user-auth # Слияние БЕЗ "fast-forward"
git branch -d feature/user-auth # Удаляем локальную ветку
git push origin develop

### 2. Ветки `release/*`

Создаются для **подготовки нового релиза** (тестирование, фикс багов, обновление документации).

- Ответвляются от: `develop` 
- Вливаются в: `develop` и `main` 
- Правила именования: `release/v1.1`, `release/2023-09`
```
**Рабочий процесс:**

```bash
# Создание ветки релиза
git checkout develop
git checkout -b release/v1.1

# В этой ветке НЕТ новой функциональности, только багфиксы!
# Тестировщики работают с этой веткой.

# Если найден баг - фиксим прямо здесь, коммиты идут и в develop тоже.
git commit -m "Fix critical bug in payment calculation"
git checkout develop
git merge --no-ff release/v1.1

# Релиз готов! Сливаем в main и помечаем тегом.
git checkout main
git merge --no-ff release/v1.1
git tag -a v1.1.0 -m "Release version 1.1.0"
git push origin main --tags

# Не забываем замержить изменения обратно в develop
git checkout develop
git merge --no-ff release/v1.1

# Удаляем ветку релиза
git branch -d release/v1.1
```
### 3. Ветки `hotfix/*`

Создаются для **срочного исправления багов в production**.

- **Ответвляются от:** `main`
- **Вливаются в:** `main` и `develop`
- **Правила именования:** `hotfix/critical-security-patch`

**Рабочий процесс:**

```bash
# Создание хотфикса на основе актуального production-кода
git checkout main
git checkout -b hotfix/urgent-bug
git tag v1.1.1 # Помечаем тегом сразу!

# Исправляем баг, делаем коммиты...
git commit -m "Fix security vulnerability in API"

# Вливаем исправление в main и develop
git checkout main
git merge --no-ff hotfix/urgent-bug
git push origin main --tags

git checkout develop
git merge --no-ff hotfix/urgent-bug
git push origin develop

# Удаляем ветку
git branch -d hotfix/urgent-bug
```
---

## Типичный рабочий процесс на примере

**Задача:** Добавить в приложение корзину покупок.

1. **Обновляем свою `develop`:** `git checkout develop && git pull origin develop`
2. **Создаем feature-ветку:** `git checkout -b feature/shopping-cart`
3. **Работаем в ветке:** Пишем код, делаем коммиты.
4. **Пушим ветку на сервер:** `git push -u origin feature/shopping-cart`
5. **Создаем Pull Request (Merge Request)** из `feature/shopping-cart` в `develop`.
6. **Team Lead или коллеги делают code review.**
7. **Исправляем замечания** (новые коммиты в ветке `feature/shopping-cart` автоматически появятся в PR).
8. **После апрува мержим PR.** Обычно используется опция **Squash and Merge** (все коммиты feature-ветки сливаются в один аккуратный коммит в `develop`).
9. **Удаляем ветку на сервере** (есть опция в интерфейсе GitHub/GitLab).
10. **Локально переключаемся на `develop`, обновляем и удаляем старую ветку:**
    ```bash
    git checkout develop
    git pull origin develop
    git branch -d feature/shopping-cart
    ```

---

## Альтернативы: GitHub Flow, Trunk-Based Development

Git Flow — не единственная модель. Выбор зависит от проекта.

|Модель|Идеально для|Ключевая идея|
|---|---|---|
|**Git Flow**|Проектов с долгими циклами разработки, строгим контролем версий (enterprise, desktop).|Есть две главные ветки (`main`, `develop`), релизные ветки.|
|**GitHub Flow**|Веб-приложений с непрерывным развертыванием (CI/CD), стартапов.|Упрощенная модель. Есть только `main`. Ветки `feature` мержатся в `main` через PR.|
|**Trunk-Based Development**|Высокопроизводительных команд, практикующих CI/CD.|Разработчики коммитят прямо в `main` (или в очень короткоживущие ветки).|

**Рекомендация:** Начинайте с **упрощенного GitHub Flow**, если у вас веб-проект и частые релизы. Используйте **полный Git Flow**, если вам нужна строгая дисциплина и контроль.

---

## Правила хорошего тона

1. **Частые коммиты:** Маленькие, атомарные коммиты с понятными сообщениями.
2. **Частый push:** Регулярно пушите свои ветки на сервер, чтобы не потерять работу.
3. **Перед мержем всегда обновляйте целевую ветку:** `git pull origin develop` перед созданием PR и мержем.
4. **Используйте `--no-ff` (no fast-forward) при мерже:** Это сохраняет историю веток и создает понятный коммит слияния.
5. **Сразу удаляйте ветки:** После успешного мержа удаляйте feature-ветки и локально, и на удаленном сервере.
6. **Code Review обязателен:** Никакой код не должен попадать в `develop` или `main` без проверки хотя бы одним другим разработчиком.

---

## Практическое задание

1. **Создайте новый репозиторий на GitHub/GitLab.**
2. **Инициализируйте структуру Git Flow:**
    ```bash
    git init
    git commit --allow-empty -m "Initial commit" # Создаем первый коммит
    git branch develop # Создаем ветку develop
    git checkout develop
    # Создайте и закоммитьте любой файл (README.md)
    git push -u origin main # Пушим main
    git push -u origin develop # Пушим develop
    ```
3. **Сымитируйте процесс разработки функции:**
    - Создайте ветку `feature/add-readme` от `develop`.
    - Добавьте содержание в [README.md](https://readme.md/), сделайте коммит.
    - Создайте Pull Request из вашей feature-ветки в `develop`.
    - Смержьте его.
4. **Сымитируйте релиз:**
    - Создайте ветку `release/v1.0` от `develop`.
    - "Обнаружьте баг" — исправьте опечатку в [README.md](https://readme.md/) прямо в release-ветке.
    - Смержьте release-ветку в `main` и `develop`, поставьте тег `v1.0.0` на `main`.

**Поздравляю! Вы освоили основы Git Flow. 🚀**