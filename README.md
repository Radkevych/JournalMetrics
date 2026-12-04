# Journal Metrics — a numbers-first theme for OJS 3.5

[Українська версія нижче](#journal-metrics--тема-для-ojs-35)

![license](https://img.shields.io/badge/license-GPL--3.0-blue) ![OJS](https://img.shields.io/badge/OJS-3.5-0a7bb5) ![locales](https://img.shields.io/badge/locales-uk%20%7C%20en-green)

## Why this theme exists

A scholarly journal lives on trust, and trust is built on what a reader can see at once: that the journal is active, that its articles are read, and that its editorial process is open and orderly. The standard OJS look hides most of this behind menus and sidebars. Journal Metrics was created for the journal Professional Pedagogics to show all of it openly. It is a child theme of the OJS 3.5 default theme that puts the numbers, the articles and the editorial process in front of the reader, helps search engines understand the site, and stays comfortable to read on any device at any time of day.

## What the theme offers

### A home page that speaks in numbers

The home page opens with the journal title, two buttons — the current issue and the instructions for authors — and four figure cards: article views, PDF downloads, the number of articles and the number of pages in the latest issue. The three most read articles of the two latest issues follow, marked with gold, silver and bronze. Below them the reader finds the complete table of contents of the latest issue, with the title, authors, DOI, views and a PDF button on every line, so the content of the journal is visible without a single extra click. The order of these blocks can be changed, so a journal may put its articles right under the title.

### An open editorial process

The line From submission to publication shows five stages: screening, review, revision, copyediting and proofreading. A round marker shows how far a manuscript has moved within the typical term of its current stage, for example day 25 of 90. The marker knows who is looking: a logged-in author sees the stage of their own submission, while other visitors see only the stage of the journal's latest manuscript, never its title or author. Under the line the theme shows how many manuscripts are at each stage right now. The terms of the stages are set in the theme options, so the line describes the real practice of the journal.

### A logical article page

The article page follows the order a reader expects: title, publication date, authors with ORCID, DOI, PDF, abstract, keywords, author biography and references. The side column holds how to cite, citation download in RIS and BibTeX, sharing, article details and usage figures. The archive shows every issue with its cover in a column of its own.

### Comfortable reading

A wide fluid layout without a sidebar works from phones to ultra-wide monitors. The main menu fits on one line on a desktop and turns into a burger menu on small screens. The top bar lets every reader change the text size in five steps and choose a light, dark or automatic theme; the automatic mode switches to the dark theme at night by the clock of the reader's device, and the choice is kept in the browser. The dark theme was checked for contrast on the home, article, issue, archive, search, login and information pages, and it works together with a journal's own stylesheet. The language switches in one click.

### Friendly to search engines

Every page has a canonical link for its language. The home page carries Periodical markup and article pages carry ScholarlyArticle markup in JSON-LD, there is a single first-level heading per page, and the markup is semantic. Language switch links are marked nofollow, so crawlers do not wander through redirects, while alternate-language links and Google Scholar tags stay with OJS itself.

### Under the editor's control

Almost everything can be adjusted in Settings → Website → Appearance → Theme without touching code: the accent colour, the tagline, the text and address of the two main links in each language, the order of the home page blocks, and whether to show the figures, the workflow line, the most read articles, the issue list, the announcement band and the additional content. The same place sets how the stage marker behaves, the length of every stage, the text size and theme buttons, and the night hours.

### Safe, light and open

The theme only reads data: it writes nothing to the database, has no forms or file uploads, and prints every value escaped. Figures are cached, so visitors and search robots are served from the cache rather than from the database. As a child theme it leaves the OJS default theme untouched and can be switched off at any moment. It is free and open source under the GNU GPL v3, comes in Ukrainian and English, and any other language can be added by copying the locale folder and translating the strings.

## Requirements and installation

The theme requires OJS 3.5.x with PHP 8.2 or newer and the default theme present. Copy the theme to plugins/themes/journalMetrics so that version.xml lies directly in that folder; if you download the repository as a ZIP, rename the extracted folder to journalMetrics. Then clear the template and data caches in Administration and choose Journal Metrics in Settings → Website → Appearance → Theme. The theme was developed and tested on the journal Professional Pedagogics, so please try it on a staging copy first and share your feedback.

Author: Oleksandr Radkevych, https://orcid.org/0000-0002-2648-5726. Licence: GNU GPL v3.

---

# Journal Metrics — тема для OJS 3.5

## Навіщо створено тему

Науковий журнал живе довірою, а довіра ґрунтується на тому, що читач бачить одразу: журнал працює, його статті читають, а редакційний процес відкритий і впорядкований. Стандартний вигляд OJS ховає більшість цього за меню й бічними панелями. Тему Journal Metrics створено для журналу «Професійна педагогіка», щоб показати все це відкрито. Це дочірня тема стандартної теми OJS 3.5, яка виносить перед читачем цифри, статті та редакційний процес, допомагає пошуковим системам розуміти сайт і лишається зручною для читання на будь-якому пристрої та в будь-яку пору доби.

## Що вміє тема

### Головна сторінка, яка говорить цифрами

Головна сторінка починається з назви журналу, двох кнопок — «Поточний випуск» та «Інструкції для авторів» — і чотирьох карток із цифрами: перегляди статей, завантаження PDF, кількість статей і кількість сторінок останнього випуску. Далі йдуть три найчитаніші статті двох останніх випусків, позначені золотом, сріблом і бронзою. Нижче читач бачить повний зміст останнього випуску: у кожному рядку є назва, автори, DOI, перегляди та кнопка PDF, тож зміст журналу видно без жодного зайвого кліку. Порядок цих блоків можна змінити, тому журнал може поставити свої статті одразу під заголовком.

### Відкритий редакційний процес

Лінія «Від подання до публікації» показує п'ять етапів: попередню оцінку, рецензування, доопрацювання, редагування та верстку. Круглий маркер показує, наскільки рукопис просунувся в межах типового строку поточного етапу, наприклад день 25 із 90. Маркер знає, хто дивиться: автор, який увійшов у систему, бачить етап власного рукопису, а решта відвідувачів бачить лише етап останнього рукопису журналу, ніколи не бачачи його назви чи автора. Під лінією тема показує, скільки рукописів перебуває на кожному етапі просто зараз. Строки етапів задаються в параметрах теми, тому лінія відображає реальну практику журналу.

### Логічна сторінка статті

Сторінка статті дотримується порядку, якого очікує читач: назва, дата публікації, автори з ORCID, DOI, PDF, анотація, ключові слова, біографія автора та література. У бічній колонці зібрано блок «Як цитувати», завантаження цитування у форматах RIS і BibTeX, поширення, відомості про статтю та показники використання. Архів показує кожен випуск з обкладинкою в окремій колонці.

### Зручне читання

Широкий адаптивний каркас без бічної колонки працює від телефонів до надширокоформатних моніторів. Головне меню вміщується в один рядок на комп'ютері й на малих екранах перетворюється на меню-бургер. Верхня смуга дає кожному читачеві змогу змінювати розмір тексту за п'ятьма кроками та вибирати світлу, темну або автоматичну тему: автоматичний режим вночі вмикає темну тему за годинником пристрою читача, а вибір зберігається в браузері. Темну тему перевірено на контрастність на головній сторінці, сторінках статті, випуску, архіву, пошуку, входу та інформаційних сторінках, і вона сумісна з власною таблицею стилів журналу. Мова перемикається одним кліком.

### Дружня до пошукових систем

Кожна сторінка має канонічне посилання для своєї мови. Головна сторінка містить розмітку Periodical, а сторінки статей — розмітку ScholarlyArticle у форматі JSON-LD, на кожній сторінці є єдиний заголовок першого рівня, а розмітка семантична. Посилання перемикача мови позначено атрибутом nofollow, щоб пошукові роботи не блукали переспрямуваннями, а посилання на інші мовні версії й метадані для Google Scholar лишаються за самою системою OJS.

### Усе під контролем редактора

Майже все можна налаштувати в розділі Налаштування → Вебсайт → Вигляд → Тема без втручання в код: акцентний колір, слоган, текст і адресу двох головних посилань для кожної мови, порядок блоків головної сторінки, а також показ цифр, лінії редакційного процесу, найчитаніших статей, списку статей випуску, смуги оголошення та додаткового вмісту. Там само задаються поведінка маркера етапу, тривалість кожного етапу, кнопки розміру тексту й теми та години «ночі».

### Безпечна, легка й відкрита

Тема лише читає дані: вона нічого не записує в базу, не має форм чи завантаження файлів, а кожне значення виводить екранованим. Цифри кешуються, тому відвідувачів і пошукових роботів обслуговує кеш, а не база даних. Як дочірня тема вона не змінює стандартну тему OJS і її можна вимкнути в будь-який момент. Тема безкоштовна, має відкритий код за ліцензією GNU GPL v3, доступна українською та англійською, а будь-яку іншу мову можна додати, скопіювавши папку локалі й переклавши рядки.

## Вимоги та встановлення

Тема потребує OJS 3.5.x з PHP 8.2 або новішим і наявної стандартної теми. Скопіюйте тему до plugins/themes/journalMetrics так, щоб файл version.xml лежав безпосередньо в цій папці; якщо ви завантажуєте репозиторій як ZIP, перейменуйте розпаковану папку на journalMetrics. Потім очистіть кеш шаблонів і кеш даних в адмініструванні та виберіть Journal Metrics у розділі Налаштування → Вебсайт → Вигляд → Тема. Тему розроблено й перевірено на журналі «Професійна педагогіка», тому спершу випробуйте її на тестовій копії та поділіться своїми відгуками.

Автор: Oleksandr Radkevych, https://orcid.org/0000-0002-2648-5726. Ліцензія: GNU GPL v3.
