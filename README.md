<img width="600" height="600" alt="image" src="https://github.com/user-attachments/assets/8fe8cb7d-cea4-4d8a-9ce9-40489a650e5f" /># 31ИСР

```
router.get('/', (req, res) => {
  const projects = db
    .prepare('SELECT * FROM projects ORDER BY id')
    .all()
  res.json(projects)
})

router.post('/', (req, res) => {
  const title = String(req.body?.title ?? '').trim()
  if (!title) return res.status(400).json({ error: 'title обязателен' })

  const result = db.prepare('INSERT INTO projects (title) VALUES (?)').run(title)
  const project = db.prepare('SELECT * FROM projects WHERE id = ?').get(result.lastInsertRowid)
  res.status(201).json(project)
})

router.get('/:id', (req, res) => {
  const id = Number(req.params.id)
  if (!Number.isInteger(id) || id <= 0) {
    return res.status(400).json({ error: 'id должен быть положительным' })
  }

  const project = db.prepare('SELECT * FROM projects WHERE id = ?').get(id)
  if (!project) return res.status(404).json({ error: 'Проект не найден' })
  res.json(project)
})

router.delete('/:id', (req, res) => {
  const id = Number(req.params.id)
  if (!Number.isInteger(id) || id <= 0) {
    return res.status(400).json({ error: 'id должен быть положительным' })
  }

  const result = db.prepare('DELETE FROM projects WHERE id = ?').run(id)
  if (result.changes === 0) return res.status(404).json({ error: 'Проект не найден' })
  res.status(204).end()
})
```
https://play.myquiz.ru/p/01119501                
                        
## Инструкция

1. Заходите на студак, папка Tech/SOFT
2. Копируете файл `ca-root.crt` на рабочий стол
3. Открываете терминал (Win+T)
4. Запускаете Хромиум `chromium --proxy-server="http://10.0.55.52:3128"`
5. Открываете настройки, пишите "Сертификаты" в поиске, там кнопка "Безопасность", затем "Настроить сертификаты" и "Центры сертификации" и импортируйте `ca-root.crt` с рабочего стола (ставите все галки)
6. Закрываете браузер, запускаете еще раз `chromium --proxy-server="http://10.0.55.52:3128"`
7. Подключаетесь к телемосту ниже

## Ссылки на миты

[Jitsy](https://meet.jit.si/31isr)
[Телемост](https://telemost.yandex.ru/j/22268504076328)

## Содержание

1. [Лидерборд](https://docs.google.com/spreadsheets/d/1QlNnNLg2CPhlmlyUgOBSfg_bartMvMlxeVB-7SPv8zw/edit?usp=sharing)
1. [UP09 Roadmap](#UP09_roadmap)
1. [UIDEV Roadmap](#UIDEV_roadmap)
1. [Как выполнять задания](#как-выполнять-задания)
1. [Документация](#документация)
1. [Полезное](#полезное)

## UP09 Roadmap

### Лабораторные

- [Лабораторная по Bruno](https://github.com/31isr/up09-bruno-lab)

## UIDEV Roadmap

### Лекции

- [Лекция Git](http://ktkv-presentations.github.io/algos-8)
- [Web-приложения и web-протоколы](https://ktkv-presentations.github.io/uidev-1/)
- [Разработка структуры Web-узла](https://ktkv-presentations.github.io/uidev-2/)
- [HTML](https://ktkv-presentations.github.io/uidev-3/)
- [Веб-доступность](https://ktkv-presentations.github.io/uidev-4/)
- [CSS - Каскадные таблицы стилей](https://ktkv-presentations.github.io/uidev-5/)
- [Текст и все с ним связанное](https://ktkv-presentations.github.io/uidev-6/)
- [Блочная модель CSS](https://ktkv-presentations.github.io/uidev-7/)
- [Макеты](https://ktkv-presentations.github.io/uidev-8/)
- [Адаптивный дизайн](https://ktkv-presentations.github.io/uidev-9/)
- [Формы](https://ktkv-presentations.github.io/uidev-10/)
- [JavaScript](https://ktkv-presentations.github.io/uidev-11/)
- [Спецификации и стандарты](https://ktkv-presentations.github.io/uidev-12/)
- [Модули в JS](https://ktkv-presentations.github.io/uidev-13/)
- [Fetch](https://ktkv-presentations.github.io/uidev-14/)
- [Bootstrap](https://ktkv-presentations.github.io/uidev-15/)
- [Архитектура проекта](https://ktkv-presentations.github.io/uidev-16/)


### Лабораторные

#### Введение в HTML

[HTML Academy #1](https://htmlacademy.ru/courses/297/)

[HTML Academy #2](https://htmlacademy.ru/courses/299)

#### Git

[Лабораторная по Git](https://github.com/31isr/uidev-git-lab)

#### HTML

[Лабораторная по HTML](https://github.com/31isr/uidev-html-lab)

#### CSS

[Тренажер по селекторам](https://flukeout.github.io/)

[Лабораторная по селекторам](https://github.com/31isr/uidev-selectors-lab)

#### Flexbox

[Тренажер по Flexbox](https://flexboxfroggy.com/)

_Если не открывается, то эта [ссылка](https://olso.folk.ntnu.no/flexboxfroggy/)_

[Лабораторная по Flexbox](https://github.com/31isr/uidev-flex-lab)

#### Grid

- [Тренажер по Grid](https://cssgridgarden.com/#ru)

_Если не открывается, то эта [ссылка](https://appbrewery.github.io/gridgarden/)_

- [Лабораторная по Grid](https://github.com/31isr/uidev-grid-lab)

> [!CAUTION]
> Все работы выше должны быть сданы до 15.03.2026

- [Лабораторная по Flex + Grid](https://github.com/31isr/uidev-flex-grid-lab)

#### Различные свойства

- [Лабораторная по тексту](https://github.com/31isr/uidev-text-lab)
- [Лабораторная по странице блога](https://github.com/31isr/uidev-blog-lab)
- [Лабораторная по псевдоклассам](https://github.com/31isr/uidev-pseudoclasses-lab)
- [Лабораторная по position: absolute](https://github.com/31isr/uidev-absolute-lab)
  
> [!CAUTION]
> Все работы выше должны быть сданы до 30.03.2026

- [Лабораторная по формам](https://github.com/31isr/uidev-form-lab)
- [Лабораторная по адаптивной верстке](https://github.com/31isr/uidev-adaptive-lab)
- [Лабораторная по BEM и CSS переменным](https://github.com/31isr/uidev-bem-lab)
- [Лабораторная - лендинг](https://github.com/31isr/uidev-landing-lab)

- [Лабораторная по JavaScript](https://github.com/31isr/uidev-js-lab)
- [Лабораторная - калькулятор](https://github.com/31isr/uidev-calc-lab)
- [Лабораторная - интерактивные элементы](https://github.com/31isr/uidev-interactive-ui-lab)
- [Лабораторная - таймер](https://github.com/31ISR/uidev-timer-lab)
- [Лабораторная - observer](https://github.com/31ISR/uidev-observer-lab)
- [Лабораторная - fetch](https://github.com/31ISR/uidev-fetch-lab)
- [Лабораторная - bootstrap](https://github.com/31ISR/uidev-bootstrap-lab)
- [Лабораторная - localstorage](https://github.com/31ISR/uidev-localstorage-lab)

## Как выполнять задания

В каждом репозитории описано как выполнять задание. В случае, если не указано, то работать по следующему принципу:

### Как начать выполнять

1. Создайте fork репозитория в организации [31isr](https://github.com/31isr) под названием `название_лабораторной-{фамилия}`

2. Переключитель на ветку `dev`/`wip` (левый-верхний угол)

3. Запустите Codespace (Code => Codespace)

_Либо запускайте сразу на нужной ветке, либо переключайтесь в терминале кодспейса_

### Как сохранять работу

Для отправки ветки `dev` на репозиторий GitHub необходимо:

- Добавить все измененные файлы в следующий коммит `git add .`

_Обратите внимание, что `.` это текущая папка. Соответственно, если вы находитесь в какой-либо папке внутри репозитория, то будут добавлены изменения только из папки_

- Создайте коммит `git commit -m "{Что делали}"`

_В кавычках постарайтесь описать что вы делали в текущем коммите, особенно если работа у вас заняла больше 1 коммита_

- Отправить коммит на GitHub `git push -u origin dev`

_Обратите внимание на последнее слово - это название вашей ветки_

### Как выполнять лабораторные работы

#### Работа

- Создайте форк репозитория в этой организации с названием `изначальное_название_репозитория-вашафамилия`
- Используя ветку dev сделайте задание
- Зафиксируйте изменения в вашем репозитории

Не мержите сами коммит, это сделаю я после проверки задания

#### Сдача

При успешном выполнении задания:

- Делайте коммит
- Захостите работу с помощью [Github Pages](#как-хостить-работу)
  _Проверьте, что на Pages все работает так, как в задумывали_
- Добавляйте [pull request](#как-делать-pull-request) из `dev` в `main` в **вашем репозитории**
- Указывайте меня ([ktkv419](https://github.com/ktkv419)) как reviewer
- _Если работу закончили на паре - покажите мне, я сразу дам комментарии по поводу выполнения_

При успешной сдаче задания pull request будет закрыт и последним сообщением перед закрытием реквеста будут написаны мои комментарии и оценка

### Как делать pull request

_Обратите внимание, что это делается в **вашем** репозитории, где вы работали_

1. Откройте вкладку Pull requests

<p align="center">
    <img src="./.repo/images/pr-1.png" width="80%" />
</p>

2. Создайте новый PR

<p align="center">
    <img src="./.repo/images/pr-2.png" width="80%" />
</p>

3. Перепроверье, что изменения сливаются из ветки `dev` (справа) в ветку `main` (слева) и создайте новый PR

<p align="center">
    <img src="./.repo/images/pr-3.png" width="80%" />
    <img src="./.repo/images/pr-4.png" width="80%" />
</p>

В случае успешной сдачи работы вы увидите мои комментарии по поводу работы, оценку и что реквест был слит с веткой main

### Как хостить работу

_Обратите внимание, что это делается в **вашем** репозитории, где вы работали_

1. Откройте настройки проекта и вкладку `Pages`

<p align="center">
    <img src="./.repo/images/host-1.png" width="80%" />
</p>

<p align="center">
    <img src="./.repo/images/host-2.png" width="80%" />
</p>

2. Укажите ветку в которой вы выполняли работу и нажмите сохранить

_чаще всего это либо `dev`, либо `wip`_

<p align="center">
    <img src="./.repo/images/host-3.png" width="80%" />
</p>

3. Удостоверьтесь, что работа была захосчена успешно

_об этом будет сигнализировать галочки у последнего коммита и в категории `Deployments`, также удостоверьтесь, что работа доступна по ссылке внутри деплоя `github-pages`_

<p align="center">
    <img src="./.repo/images/host-4.png" width="80%" />
</p>

<p align="center">
    <img src="./.repo/images/host-5.png" width="80%" />
</p>

## Документация/Полезное

- [MDN - официальная документация HTML/CSS/JS](https://developer.mozilla.org/ru/docs/Web/)
- [Дока - более практическая документация](https://doka.guide/)
- [Git шпаргалка](https://github.com/cyberspacedk/Git-commands)
