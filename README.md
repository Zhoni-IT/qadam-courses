# Qadam Courses — онлайн курс платформасы

Сәлеметсіз бе, ағай!

Бұл репозиторийге «Онлайн курс платформасы» тақырыбындағы **№7–10 зертханалық жұмыстарымды және СӨЖ №2 материалдарын** жинадым. Жоба СӨЖ №1-дегі Qadam Courses платформасын жалғастырады. Каталог, сабақтар, курсқа жазылу және оқу прогресі SQLite-де сақталады. №7 жұмысы үшін MongoDB мен MySQL мысалдарын осы платформаға қостым.

## Бағалауға арналған материалдар

| Жұмыс | Тексеруге болатын нәтиже | Материал |
|---|---|---|
| №7 · Дерекқор | Native MongoDB және Mongoose CRUD, mysql2 сұраныстары, Sequelize байланыстары | [Дерекқор коды](src/lab) · [DataGrip нұсқаулығы](docs/MAC_DATAGRIP_KZ.md) |
| №8 · Валидация | Браузер, Express және дерекқор деңгейіндегі тексерулер, тоғыз HTTP статусы | [Қате middleware-і](src/errors.js) · [Тесттер](tests/api.test.cjs) |
| №9 · Аутентификация | Браузерден тіркелу мен кіру, bcrypt, мерзімі шектеулі JWT | [Аутентификация коды](src/auth.js) |
| №10 · Авторизация | Admin курс қосады, өңдейді және жояды. Customer өз жазылуын басқарады | [Рөлдер мен иелік тексерілетін маршруттар](routes/api.js) |
| СӨЖ №2 · REST API | Frankfurter валюта бағамы, Swagger, Postman және орналастыру конфигурациясы | [PDF есеп](docs/SOZH2_Report_KZ.pdf) · [OpenAPI](docs/openapi.json) · [Postman жинағы](postman/Qadam.postman_collection.json) · [Орналастыру нұсқаулығы](docs/DEPLOYMENT_KZ.md) |

Қорғауда платформаны браузерден, мәртебе кодтары мен JSON жауаптарын Postman-нан, қорғалған сұранысты Swagger-ден, ал база жазбаларын DataGrip-тен көрсетемін. Linux-тағы тексеруде **20 Node тесті және Postman жинағындағы 121 Newman тексеруі өтті**. [Тексеру дәлелдері](docs/evidence/README_KZ.md) · [Бес қорғау сценарийі](docs/DEFENSE_KZ.md)

## Жылдам іске қосу

Docker Desktop-ты ашыңыз. GitHub репозиторийін Mac-та терминалдан жүктеп, жоба түбіріне кіріңіз. Төмендегі командалар macOS zsh қабығында орындалады.

```zsh
git clone https://github.com/Zhoni-IT/qadam-courses.git
cd qadam-courses
uname -m
docker compose version
cp -n .env.example .env
chmod 600 .env
for key in JWT_SECRET ADMIN_PASSWORD MYSQL_PASSWORD MYSQL_ROOT_PASSWORD MONGO_PASSWORD; do
  if grep -qx "${key}=" .env; then
    value="$(openssl rand -hex 24)"
    sed -i '' "s/^${key}=$/${key}=${value}/" .env
  fi
done
docker compose up --build -d
docker compose ps
docker compose logs --tail=60 api mysql mongo
curl -fsS http://127.0.0.1:3000/health
```

- Платформа — **http://127.0.0.1:3000**.
- Swagger — **http://127.0.0.1:3000/api-docs/**. OpenAPI JSON — **http://127.0.0.1:3000/api/openapi.json**.
- Admin email — `admin@qadam.test`. Құпиясөзді өз `.env` файлыңыздағы `ADMIN_PASSWORD` жолынан алыңыз. Seed алғашқы іске қосуда орындалады. Қайта шақыру: `docker compose exec api npm run seed`.
- Толық реті, Postman импорты және DataGrip — [MacBook нұсқаулығы](docs/MAC_DATAGRIP_KZ.md).
- Бұлтқа дайындау — [GitHub және Railway](docs/DEPLOYMENT_KZ.md). Бес қорғау — [жеке сценарийлер](docs/DEFENSE_KZ.md).

## Архитектура және деректер

| Бөлік | Compose ішінде | Mac / DataGrip | Қай жерде не сақталады |
|---|---|---|---|
| Express / EJS | `api:3000` | `127.0.0.1:3000` | Браузер, REST API, Swagger |
| SQLite | `/data/platform.sqlite`, `sqlite_data` | Data Source **SQLite**, `snapshots/catalog.sqlite` | Негізгі `courses`, `teachers`, `lessons`, `students`, `student_profiles`, `users`, `enrollments`, `progress` |
| MongoDB | `mongo:27017`, `mongo_data` | `127.0.0.1:27018`, `qadam_lab`, auth DB `admin` | Native `course_notes`, Mongoose `course_reviews` |
| MySQL | `mysql:3306`, `mysql_data` | `127.0.0.1:3307`, `qadam_lab` | mysql2 `workshop_sessions`, Sequelize `orm_users`, `orm_profiles`, `orm_courses`, `orm_lessons`, `orm_enrollments` |

Браузердегі **Курс қосу → SQLite → `courses`**. DataGrip-те жаңа көшірме алу үшін `docker compose exec -T api node scripts/sqlite-snapshot.cjs` ағынын файлға жазыңыз. Толық атомарлы команда нұсқаулықта. MySQL мен MongoDB-ге DataGrip тікелей қосылады. Порт немесе база атауын өзгертсеңіз, `.env` мәндерін қолданыңыз.

Алғашқы іске қосуда бастапқы SQLite схемасы мен үш курс, `users` кестесі, Mongo коллекциялары, MySQL кестелері мен байланыстары дайындалады. СӨЖ №1 архивінде дайын SQLite файлы болған жоқ. Ондағы SQL схемасы, бастапқы seed, беттер, JSON/XML, сүзгілер, ресурстарды басқару және прогресс логикасы пайдаланылды. СӨЖ №1-ден бөлек сақталған базаны көшіру жолы [MacBook нұсқаулығында](docs/MAC_DATAGRIP_KZ.md).

## №7 ЗЖ — деректер қорымен байланыстыру

SQLite-де СӨЖ №1-дің каталогы, сабақтары, студенттері және оқу прогресі сақталады. MySQL мен MongoDB-де сол тақырыпқа арналған шеберхана, курс жоспары, пікір және ORM байланыстары бар. [Негізгі SQL схемасы](db/schema.sql) · [Compose қызметтері](compose.yaml)

| PDF-тегі бөлім | Жобада қалай орындалды | API және дерек |
|---|---|---|
| MongoDB native driver | `MongoClient` қосылымын ашады. `notes` тікелей `insertOne`, `findOne`, `findOneAndUpdate`, `deleteOne` әдістерін қолданады. BSON `ObjectId` тексеріледі, `$jsonSchema` құжат өрістерін шектейді. [Код](src/lab/mongo.js) | `/api/lab/native-notes` → MongoDB `course_notes` |
| Mongoose | `createConnection` арқылы қосылады. `CourseReview` моделі `Schema`, ұзындық және міндетті өрістерді қолданады. `reviews` толық CRUD орындайды. [Код](src/lab/mongo.js) | `/api/lab/mongoose-reviews` → MongoDB `course_reviews` |
| mysql2 жеке қосылым | `mysql2/promise` арқылы connection ашылады. Бір транзакция ішінде INSERT, SELECT, UPDATE, DELETE орындалады. `finally` қосылымды жабады. [Код](scripts/mysql-single.cjs) | `docker compose exec api npm run mysql:single` → 12 орын 18 болады, `deleted: 1`, `remaining: 0` |
| mysql2 connection pool | `createPool` қосылымдарды қайта пайдаланады. `execute(sql, values)` сұранысқа `?` параметрлерін бөлек береді. MySQL `CHECK` орын санын 1–500 аралығында шектейді. [Код](src/lab/mysql.js) | `/api/lab/mysql-sessions` → MySQL `workshop_sessions` |
| Sequelize | `authenticate` қосылымды тексереді, `sync` модель кестелерін дайындайды. `findAll`, `findByPk`, `create`, `update`, `destroy` арқылы ORM CRUD орындалады. [Код](src/lab/sequelize.js) | `/api/lab/sequelize-courses` → MySQL `orm_courses` |

[Зертхана маршрутизаторы](src/lab/index.js) төрт ресурсқа да бір API үлгісін береді. Әкімші `POST` арқылы жазба қосады, `GET /:id` арқылы оқиды, `PUT /:id` арқылы өңдейді және `DELETE /:id` арқылы жояды. Тексерілген рет — **201 → 200 → 200 → 204 → 404**. Соңғы 404 жойылған ID бойынша қайта оқығанда шығады.

| Sequelize байланысы | MySQL-де сақталуы | Бақыланатын нәтиже |
|---|---|---|
| User–Profile · 1:1 | `orm_profiles.user_id` бірегей | Әли пайдаланушысының бір `profile` объектісі бар |
| Course–Lesson · 1:N | `orm_lessons.course_id` сыртқы кілті | `orm-rest` курсында екі сабақ бар |
| User–Course · N:M | `orm_enrollments` кестесіндегі `user_id` және `course_id` | Әли екі курсқа жазылған, `orm-rest` курсында екі тыңдаушы бар |

**Тексеру реті.** Postman-да әкімші болып кіріп, №7 папкасындағы CRUD сұраныстарын жүргізіңіз. 201 жауабындағы MongoDB `_id` немесе MySQL `id` мәнін DataGrip-тегі сәйкес коллекциядан не кестеден іздеңіз. `GET /api/lab/sequelize/associations` жауабынан `users[].profile`, `users[].courses`, `courses[].lessons` және `courses[].students` өрістерін қараңыз. DataGrip-ке қосылу мәндері мен дайын SELECT сұраныстары жеке нұсқаулықта берілген. [DataGrip нұсқаулығы](docs/MAC_DATAGRIP_KZ.md)

## №8 ЗЖ — валидация және қателерді өңдеу

| Қабат | Жобадағы қызметі | Нақты мысал |
|---|---|---|
| Браузер | HTML формасы енгізудің пішімі мен міндетті өрістерді тексереді. Интерфейс API жауабындағы қате хабарламасын көрсетеді. [Аккаунт формасы](views/account.ejs) · [Интерфейс коды](public/app.js) | Email өрісінің пішімі, бос өріс, курс бағасы |
| Express | `credentials` тіркелуді тексереді. `validate` негізгі ресурстар мен №7 модельдерінің типін, диапазонын және байланысын тексереді. `rules` бизнес-шарттарды орындайды. [Аккаунт](src/auth.js) · [Ресурс ережелері](src/service.js) · [№7 ережелері](src/lab/index.js) | Курс бағасы бүтін 0–10 000 000 болуы керек. `draft` курсқа белсенді жазылу ашылмайды. |
| Дерекқор | SQLite `CHECK`, `UNIQUE`, `FOREIGN KEY` шектеулерін, MongoDB `$jsonSchema` және MySQL `CHECK` пен кілттерді қолданады. [SQLite схемасы](db/schema.sql) · [MongoDB](src/lab/mongo.js) · [MySQL](src/lab/mysql.js) | Бір email қайталанбайды. Студент пен курс жұбы бір рет жазылады. Байланысқан ресурс болуы керек. |

[Ортақ қате middleware-і](src/errors.js) HTTP статусын және `success: false`, `code`, `message` өрістерін қайтарады. Өріс қатесі кезінде `details` қосылады. `X-Request-Id` жауапты сервер журналымен байланыстырады. Ішкі қатенің клиентке арналған хабарламасы жалпы сипатта.

| HTTP | Қайталанатын сценарий | JSON ішінен көрінетін код |
|---:|---|---|
| 400 | Қате email арқылы тіркелу | `VALIDATION_ERROR` және `details.email` |
| 401 | Қате пароль, токенсіз, жарамсыз немесе мерзімі өткен JWT | `INVALID_CREDENTIALS`, `TOKEN_REQUIRED`, `INVALID_TOKEN`, `TOKEN_EXPIRED` |
| 403 | Customer токенімен курс қосу | `FORBIDDEN` |
| 404 | Admin жойған курс ID-ін қайта сұрау | `NOT_FOUND` |
| 409 | Бір email-мен қайта тіркелу | `EMAIL_IN_USE` |
| 422 | Жоба күйіндегі seed курсқа жазылу | `COURSE_NOT_PUBLISHED` |
| 429 | Оқшауланған тест серверіне бағамды төртінші рет сұрау | `RATE_LIMITED` және `Retry-After` тақырыбы |
| 500 | Тест серверіндегі күтпеген ішкі ақау | `INTERNAL_ERROR` |
| 503 | Тест серверіндегі сыртқы сервис ақауы | `FX_UNAVAILABLE` |

**Тексеру реті.** Newman барлық жағдайды автоматты тексереді. Postman Desktop-та №8 папкасын қолмен жүргізу үшін 500, 503 және 429 сұраныстарына арналған оқшау тест серверін бөлек терминалда қосыңыз. Ол тек жергілікті 3011 портында жарияланады және жадыдағы SQLite пайдаланады. [Оқшау тест сервері](tests/fixture.cjs)

```zsh
docker compose run --rm --build -p 127.0.0.1:3011:3011 tests node tests/fixture.cjs
```

## №9 ЗЖ — аутентификация

1. **Тіркелу.** Браузердегі `/account` формасы немесе `POST /auth/register` сұранысы атты, email-ді және құпиясөзді қабылдайды. Email кіші әріпке келтіріліп, бірегейлігі тексеріледі. `bcrypt.hash` құпиясөздің хэшін жасайды. Бір SQLite транзакциясында студент, оның профилі және `users` жазбасы құрылады. Жауап — **201** және қауіпсіз `user` объектісі. [Тіркелу коды](src/auth.js)
2. **Кіру.** `POST /auth/login` email бойынша аккаунтты оқиды, `bcrypt.compare` құпиясөзді тексереді және сәтті болса **200** мен JWT қайтарады. JWT әдепкіде 3600 секунд жарамды. [Login коды](src/auth.js)
3. **Токенді тексеру.** Қорғалған сұраныста `Authorization: Bearer <token>` жіберіледі. `authenticate` HS256 қолтаңбасын, issuer, audience және токен мерзімін тексереді. `sub` бойынша аккаунт базадан оқылып, `req.user` мәні беріледі. [Middleware](src/auth.js)
4. **Рөл беру.** Ашық тіркелу кезінде `role=admin` жіберілген жағдайда да жауаптағы рөл — `customer`. Әкімші Compose ортасындағы `ADMIN_*` мәндерімен бастапқы seed кезінде құрылады. [Seed](scripts/seed.cjs)

`POST /api/register` және `POST /api/login` — зертханаға арналған балама жолдар. Екі нұсқа бір handler-ді және бірдей тексеру ережелерін қолданады. [Маршруттардың байланысы](src/app.js)

**Тексеру реті.** Postman-дағы №9 папкасынан тіркелуді, дұрыс және қате login-ді, сосын токенсіз `GET /api/profile` сұранысын орындаңыз. №9-дың бес негізгі нәтижесі — **201, 400, 200 + JWT, 401, 401**. [Автоматты тесттер](tests/api.test.cjs)

## №10 ЗЖ — авторизация

Аутентификация аккаунтты анықтайды. Авторизация сол аккаунтқа рұқсат етілген әрекетті тексереді. Мысалы, **екеуі де аккаунтқа кіргеннің өзінде** customer-ге курс қосу үшін 403 қайтады, admin-ге 201 қайтады. [Рөлді тексеру](src/auth.js) · [Маршруттар](routes/api.js)

- **Қонақ** каталогты `GET /api/courses` арқылы қарай алады. Профильге Bearer токені қажет.
- **Customer** курсқа жазылып, өз жазылуларын `GET /api/enrollments` арқылы көреді. Өз жазылуының күйін `PUT /api/enrollments/:id` арқылы өзгертіп, `DELETE` арқылы жоя алады. `owns` тексерісі нақты жазбаның иесін анықтайды. Екінші customer осы ID-ді пайдаланып өңдеуге немесе жоюға тырысқанда **403** алады.
- **Admin** `POST /api/courses`, `PUT /api/courses/:id` және `DELETE /api/courses/:id` арқылы каталогты басқарады. Браузердегі `/manage` беті де осы API-ді қолданады. Браузерде жүргізілген тексеруде жаңа курс SQLite-де қосылды, атауы жаңарды, кейін жойылды. Жойылған ID үшін API **404** қайтарды. [Басқару беті](views/manage.ejs) · [Браузерлік тексеру нәтижесі](docs/evidence/browser-results.json)

**Тексеру реті.** №9 папкасында customer және admin токендерін алыңыз. Содан кейін №10 папкасында алдымен бірдей курс қосу әрекетін екі рөлмен салыстырыңыз. Екі customer сценарийінде бөгде жазылымға `PUT` пен `DELETE` 403 беретінін тексеріңіз. №10-ның бес негізгі нәтижесі — **200, 403, 201, 200, 401**. [Postman жинағы](postman/Qadam.postman_collection.json)

## СӨЖ №2 — қауіпсіз REST API және сыртқы интеграция

| Бағалау бөлігі | Жобада қалай орындалды және қайдан тексеріледі |
|---|---|
| СӨЖ №1-ді жалғастыру | SQLite схемасы, каталогтың JSON/XML экспорты, сабақтар, курсқа жазылу және прогресс сақталды. Бұрынғы SQLite схемасының жаңартуын тест тексереді. [Дерекқор](src/db.js) · [Тест](tests/api.test.cjs) |
| Қауіпсіз кіру және рұқсат | Құпиясөз bcrypt арқылы хэштеледі, JWT қолтаңбасы тексеріледі, әкімшілік әрекеттер рөлмен, жеке жазбалар иесімен шектеледі. [Аутентификация](src/auth.js) · [Авторизация](routes/api.js) |
| Сыртқы API | `GET /api/courses/1/price/USD` Frankfurter бағамы бойынша курс бағасын түрлендіреді. USD, EUR және GBP қолданылады. Таймаут — 3500 мс, баға кэші — 5 минут. Қолжетімсіз провайдер кезінде API 503 қайтарады. [Интеграция коды](src/integration.js) |
| Swagger және OpenAPI | `/api-docs/` әр маршруттың сұраныс, жауап және рұқсат үлгілерін көрсетеді. **Authorize** арқылы JWT енгізіп, `GET /api/profile` орындауға болады. [OpenAPI JSON](docs/openapi.json) |
| Postman және тесттер | Папкалар №9 → №10 → №7 → №8 → СӨЖ №2 ретімен орындалады. Жинақ 59 сұраныс пен 121 тексеруден өтті. Node жиынтығында 20 тест өтті. [Collection](postman/Qadam.postman_collection.json) · [Environment](postman/Qadam.local.postman_environment.json) · [Дәлелдер](docs/evidence/README_KZ.md) |
| Орналастыру | API, SQLite, MySQL және MongoDB Compose арқылы көтеріліп, `docker compose down` және қайта іске қосудан кейін деректердің сақталуы тексерілді. Код осы GitHub репозиторийінде. Railway-ге арналған конфигурация мен жариялау қадамдары дайын, веб-қызметтің қоғамдық URL-і үшін Railway-де deploy жасау қажет. [Орналастыру нұсқаулығы](docs/DEPLOYMENT_KZ.md) |
| Есеп және қорғау | СӨЖ №2 есебінде нақты API нәтижелері мен Postman скриншоттары берілген. [PDF есеп](docs/SOZH2_Report_KZ.pdf) · [Бес қорғау сценарийі](docs/DEFENSE_KZ.md) |

Нақты интеграцияда 2026 жылғы 4 желтоқсанда Frankfurter бағамы бойынша **15 000 ₸ → 32,78 USD** шықты. Бөлек тест әдейі жасалған таймаутта `503 FX_UNAVAILABLE` қайтатынын растады. [Нақты провайдер жауабы](docs/evidence/frankfurter-provider.json) · [Платформаның API жауабы](docs/evidence/frankfurter-compose.json)

## Рөлдер және негізгі маршруттар

СӨЖ №2-дегі **User** рөлінің кодтағы атауы — **`customer`**. JWT жіберу пішімі — `Authorization: Bearer <token>`.

| Әрекет | Қонақ | Customer | Admin |
|---|---|---|---|
| `POST /api/register`, `POST /auth/register` және екі `login` нұсқасы | Иә | Иә | Иә |
| `GET /api/courses`, `GET /api/courses/:id`, `GET /api/teachers`, `GET /api/lessons`, XML және бағам | Иә | Иә | Иә |
| `GET /api/profile` | 401 | Өз профилі | Өз профилі |
| `POST /api/courses`, `PUT/DELETE /api/courses/:id` және оқытушы/сабақ өзгерістері | 401 | 403 | Иә |
| `/api/students` CRUD, `/api/lab/*` | 401 | 403 | Иә |
| `/api/enrollments`, `/api/progress`, `/api/enrollments/:id/summary` | 401 | Өз жазбалары | Барлық жазба |

Admin құру — сенімді seed. Ашық тіркелуде `role=admin` берілсе де, сервер `customer` тағайындайды. JWT әдепкіде 3600 секундқа беріледі. Бағам endpoint-іне бір клиентке минутына 8 сұраныс, екі тіркелу және екі login маршрутына ортақ минутына 30 сұраныс беріледі. Swagger барлық API операциясын және оның рұқсатын сипаттайды.

## Тексеру

```zsh
docker compose run --rm --build tests
docker compose run --rm --build tests npm run test:postman
docker compose exec api npm run mysql:single
```

Бірінші команда жадыдағы SQLite, жергілікті HTTP имитациясы және уақытша жаңарту файлын қолданады. Екінші команда Postman Collection-ды Newman арқылы жүгіртеді. Онда №7, №9, №10 және №8-дің қалыпты сұраныстары Compose API-ге барады. 500, 503 және 429 бөлек тест серверіне жіберіледі. СӨЖ №2 папкасы нақты Франкфуртер сервисін тексереді. Толық пакет тазадан тексерілгенде үш контейнер `healthy`, Node тесттері **20/20**, Newman **59 сұраныс / 121 тексеру** нәтижесін берді.

## Талаптардың орындалуы

| Жұмыс | PDF-тегі нақты талап | Іске асырылған файл/функция | Қалай тексеремін | Күтілетін нәтиже | Тексерілген нәтиже |
|---|---|---|---|---|---|
| №7 · MongoDB | Қосылу, қосу, оқу, жаңарту, жою, Express | `src/lab/mongo.js` → `MongoClient`, `notes`, `src/lab/index.js` | Admin, Postman №7 **Native MongoDB** және DataGrip `course_notes` | 201 → 200 → 200 → 204 → 404 | Newman барлық бес статус пен өрістерді растады |
| №7 · Mongoose | Қосылу, Schema, CRUD және Express | `src/lab/mongo.js` → `createConnection`, `CourseReview`, `reviews` | Admin, Postman №7 **Mongoose** және `course_reviews` | 201 → 200 → 200 → 204 → 404 | Newman барлық бес статус пен өрістерді растады |
| №7 · mysql2 | Жеке connection, query, close, Promise API | `scripts/mysql-single.cjs` → `createConnection`, `execute`, `end` | `docker compose exec api npm run mysql:single` | 12 → 18 орын, жойылған 1, қалған 0 | Скрипт және MySQL контейнері арқылы тексерілді |
| №7 · mysql2 | Негізгі CRUD, параметрлер, pool және Express | `src/lab/mysql.js` → `createPool`, `execute(sql, values)` | Postman №7 **mysql2 pool**, `workshop_sessions` | 201 → 200 → 200 → 204 → 404 | Newman арқылы расталды |
| №7 · Sequelize | Қосылу, модельдер, сұраныстар, CRUD және Express | `src/lab/sequelize.js` → `authenticate`, `sync`, `courses` | Postman №7 **Sequelize** және `orm_courses` | 201 → 200 → 200 → 204 → 404 | Newman арқылы расталды |
| №7 · Sequelize | 1:1, 1:N және N:M | `src/lab/sequelize.js` → `hasOne`, `hasMany`, `belongsToMany`, `include` | **Sequelize · үш байланыс**, нұсқаулықтағы үш SELECT | Әлиде профиль және ≥2 курс, REST курсында ≥2 сабақ пен ≥2 тыңдаушы | Бірге оқылған өрістер Newman арқылы расталды |
| №8 | Модель валидациясы және үш қабат | `public/app.js`, `views/account.ejs`, `src/auth.js`, `src/service.js`, `src/lab/index.js`, DB шектеулері | Браузердегі required, email және баға, Node тесттеріндегі тип/аралық/SQL | Клиентте кері байланыс, серверде 400, DB-де CHECK/FK/UNIQUE | Node және браузер тексерулері өтті |
| №8 | 400, 401, 403, 404, 409, 422, 429, 500, 503 | `src/errors.js`, `routes/api.js`, `tests/fixture.cjs` | Postman №8, Node тесттері | Тиісті HTTP және `success:false`, `code`, `message` | Тоғыз статус расталды, 500/503 имитацияда |
| №9 | Тіркелу, login, міндетті өрістер, email бірегейлігі, bcrypt, JWT | `src/auth.js`, `src/app.js`, `db/schema.sql` | 1–5 тест, Postman №9, браузердің /account беті | 201, 400, 200+JWT, 401, 401 | 1–5 өтті, екі alias тексерілді |
| №9 | Bearer тақырыбы, JWT қолтаңбасы, мерзімі, `req.user` | `src/auth.js` → `authenticate` | Токенсіз, жалған және мерзімі өткен JWT, жұмыс істейтін профиль | 401/401/401 және 200 | Node тесттері өтті |
| №10 | Ашық ресурс, профиль, admin POST/PUT/DELETE және рөлдер | `routes/api.js`, `requireRole`, `views/manage.ejs` | 6–10, браузерде add → edit → delete | 200, 403, 201, 200, 401 | 6–10 өтті. Браузердегі жоюдан соң API 404 және SQLite жолы жоқ |
| №10 | Customer өз дерегін ғана басқарады | `routes/api.js` → `owns`, `accountRows` | Екі customer арқылы тізім, PUT/DELETE және progress | Өзінікі 200, бөтен жазбаға 403 | Node және Postman арқылы расталды |
| СӨЖ №2 | `/auth/*`, JWT, RBAC және сыртқы HTTP сервисі | `src/auth.js`, `routes/api.js`, `src/integration.js` | Login, профиль, KZT бағамы, таймаут имитациясы | 200 нақты бағам; 503 имитация | Frankfurter KZT → USD қайтарды; таймаут тесті өтті |
| СӨЖ №2 | Swagger/OpenAPI және Postman | `src/openapi.js`, `docs/openapi.json`, `postman/*.json` | Swagger Authorize → профиль, Postman жинағы | 200, қойылған тексерулер өтеді | Swagger Bearer 200; Newman 59/59, 121/121 |
| СӨЖ №2 | GitHub, орналастыру, env, сыртқы тексеру | `railway.toml`, `docs/DEPLOYMENT_KZ.md`, `Dockerfile` | GitHub → Railway → /health, каталог, login, профиль, Swagger | Қоғамдық URL және сыртқы тест нәтижелері | Бастапқы код GitHub-та жарияланды. Railway URL-і деплойдан кейін тексеріледі. |
| СӨЖ №2 | README, PDF есеп, қорғау | `README.md`, `docs/SOZH2_Report_KZ.pdf`, `docs/DEFENSE_KZ.md` | Файлдарды ашу | Қазақша есеп және бес қорғау сценарийі | PDF беттері, қаріптер, суреттер және кестелер тексерілді |

№7 PDF-інің екі беті көрініс бойынша тексерілді. Тарау сілтемелері MongoDB, mysql2 және Sequelize болып бөлінеді. №8 кестесі және №9–10 біріктірілген PDF-тегі он сценарий жеке тексерілді. Үш дәрістегі драйвер мен ORM, үш қабатты валидация және JWT/RBAC түсіндірмелері код пен қорғау материалдарында қолданылды.
