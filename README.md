# Лабораторна робота 4

Розгорнув і перевірив бойлерплейт бекенду [typeorm-express-typescript](https://github.com/mkosir/typeorm-express-typescript) (Express, TypeORM, Postgres). Запустив його в Docker, перевірив таблиці й сіди в базі, протестував авторизацію і захищені ендпоінти в Postman, пройшов вправу з міграцією і дебаг. Опис самого бойлерплейта від автора лежить у `docs/boilerplate-README.md`.

Від методички відійшов в одному місці: база не в контейнері на моєму ПК, а на моєму окремому сервері Postgres (`inotsleep.com`, база й користувач `kpz_lab4`). Docker піднімає тільки контейнер бекенду. Запуск із базою в контейнері, як у методичці, теж лишився: `npm run docker:dev`.

Працював на Windows 11 з Node.js 24.21.0, npm 11.19.0, Docker Desktop 4.93 (Engine 29.8.1, WSL 2.7.13) і VS Code замість WebStorm.

Запуск

```bash
git clone -c core.autocrlf=false https://github.com/INotSleep/backend-boilerplate-lab4.git
cd backend-boilerplate-lab4
npm install
cp .env.example .env
```

У `.env` треба вказати свою базу: `PG_HOST`, `PG_PORT`, `POSTGRES_USER`, `POSTGRES_PASSWORD`, `POSTGRES_DB`. Сам `.env` у репозиторій не потрапляє, в `.env.example` є підказки для кожного варіанту.

```bash
npm run migration:run:dev
npm run seed:run:dev
npm run dev
```

Або те саме в Docker, з тим самим `.env`. Контейнер сам виконує міграції й сіди:

```bash
npm run docker:remote
```

Сервер слухає `http://localhost:4000`, ендпоінти під `/v1`. Вхід для перевірки: `admin@admin.com` / `pass1` (роль ADMINISTRATOR) або `standard@standard.com` / `pass1` (роль STANDARD).

Що змінив у бойлерплейті

Склонував з `-c core.autocrlf=false`, бо в мене Git за замовчуванням ставить CRLF, а `scripts/*.sh` виконуються в Linux-контейнері.

Скрипти `dev`, `migration:*` і `seed:*:dev` переписав через `cross-env` і прямий виклик `node_modules/typeorm/cli.js`, як у методичці. Без цього `cmd.exe` не розуміє запис `ЗМІННА=значення команда`, а `.bin/typeorm` на Windows є shell-обгорткою, яку `ts-node` не може виконати. Префікс `PG_HOST=localhost` зі скриптів прибрав, адреса бази тепер тільки в `.env`.

`cross-env` спочатку встановився версії 10, а вона потребує Node.js 20. Образ бекенду зібраний на `node:16.14.0-alpine`, тому в контейнері `npm run dev` не запустився б. Поставив `cross-env@7`, з ним працює і на Windows, і в контейнері.

Для зовнішньої бази додав `docker-compose.remote-db.yml` і скрипт `npm run docker:remote`. Там тільки сервіс `be_boilerplate`, без `db_postgres`. У `scripts/be-node-dev.sh` очікування бази брало порт 5432 жорстко, тепер береться `PG_PORT`. Порт контейнерної бази в `docker-compose.dev.yml` змінив на `8432:5432`, як просить методичка.

Postman-колекція з репозиторію не працювала: `baseUrl` дорівнював `http://localhost:4000`, і запити йшли на `/login` та `/users`, а сервер слухає `/v1/auth/login` і `/v1/users`. Усе поверталося 404. Виправив `baseUrl` на `{{host}}/v1` і додав `/auth` до запитів авторизації. Запит `/misc/change-language` все одно дає 404, такого маршруту в коді немає.

`.env` у бойлерплейті був у git разом із паролем. Прибрав його з індексу, додав у `.gitignore` і створив `.env.example`.

Запуск у Docker

Після `npm run docker:remote` контейнер встановив bash, дочекався `inotsleep.com:5432`, виконав `migration:run` і `seed:run` (обидва відповіли `No migrations are pending`, бо базу я вже підготував раніше) і запустив застосунок. У лозі є `Database connection success`, база `kpz_lab4`.

![Контейнер be_boilerplate і його лог у Docker Desktop](docs/report/01-docker-container-log.png)

Після перевірки видалив контейнер командою `docker compose ... down`. У compose стоїть `restart: always`, і без цього контейнер після кожного перезапуску займав би порт 4000. Образ лишився, повторний запуск знову через `npm run docker:remote`.

Перевірка бази

Підключився до бази в pgAdmin. У `kpz_lab4` є таблиці `users`, `migrations` і `typeorm_metadata`. У `users` 11 рядків: 10 із сідів і користувач, якого я зареєстрував через `/v1/auth/register`.

![Таблиця users у pgAdmin](docs/report/07-pgadmin-users.jpg)

У `migrations` записані `CreateUsers`, `SeedUsers` і моя `AddUserBio` з вправи нижче.

![Таблиця migrations у pgAdmin](docs/report/08-pgadmin-migrations.jpg)

Тестування API

Імпорт колекції в Postman без акаунта недоступний, тому запити з неї зібрав вручну. Запити йшли в бекенд у контейнері, це видно за шляхами `/app/src/...` у стеку помилок.

Login з `admin@admin.com` повертає 200 і токен `Bearer ...`.

![POST /v1/auth/login, 200](docs/report/02-postman-login.png)

З токеном адміністратора `GET /v1/users` повертає список користувачів.

![GET /v1/users від admin, 200](docs/report/03-postman-users-admin.png)

З токеном `standard@standard.com` той самий запит повертає 401 з поясненням `Current role: STANDARD. Required role: ADMINISTRATOR`. Бойлерплейт тут віддає 401, хоча за змістом це 403.

![GET /v1/users від standard, 401](docs/report/04-postman-users-standard.png)

Свій профіль звичайний користувач отримати може: `GET /v1/users/2` повертає 200. Чужий `/v1/users/3` дає 401.

![GET /v1/users/2 від standard, 200](docs/report/05-postman-own-profile.png)

Без заголовка `Authorization` сервер повертає 400 `Authorization header not provided`. Неправильний пароль при вході дає 404 `Incorrect email or password`.

![GET /v1/users без токена, 400](docs/report/06-postman-no-token.png)

Етап 2: застосунок на Windows

Окремо запустив `npm run dev` на Windows. Перший запуск з `.env` бойлерплейта дав `getaddrinfo ENOTFOUND db_boilerplate`: це ім'я контейнера, і його знає тільки DNS усередині мережі Docker. Після того як вписав у `.env` адресу свого сервера, з'явилося `Database connection success`. Той самий `.env` працює і для контейнера, і для запуску на Windows, бо база в обох випадках зовнішня.

Вправа з міграцією

Нічого не змінюючи в коді, виконав `npm run migration:generate -- Check`. У згенерованій міграції були `DROP COLUMN` і повторне створення колонок `email`, `username` і `name`. Причина в тому, що в базі ці колонки мають довжину (100, 40, 40), а в `User.ts` її немає.

Запуск цієї міграції впав з `column "email" of relation "users" contains null values` і відкотився (ROLLBACK). До і після запуску в `users` було 11 рядків з email, дані не постраждали.

Видалив міграцію `Check` і додав `length: 100`, `length: 40`, `length: 40` у `User.ts`. Повторна генерація відповіла `No changes in database schema were found`. Потім додав поле `bio` (`@Column({ nullable: true })`). Згенерована `AddUserBio` містить тільки `ADD "bio"` і `DROP COLUMN "bio"` у `down`, я її прочитав і застосував. Колонка `bio` є в базі.

Дебаг

Додав конфігурацію `dev` у `.vscode/launch.json`, вона запускає `npm run dev` під відладчиком VS Code. Поставив breakpoint на пошуку користувача в `src/controllers/auth/login.ts` і надіслав Login з Postman. Виконання зупинилося на рядку 15, у змінних видно `email` і `password` з тіла запиту, а в Debug Console є підключення до `kpz_lab4`.

![Зупинка на breakpoint у login.ts](docs/report/09-vscode-breakpoint.png)
