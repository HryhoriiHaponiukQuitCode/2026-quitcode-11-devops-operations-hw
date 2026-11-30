# Здача WS11

Скорочення: WS (workshop — заняття курсу), PM (project manager — менеджер проєкту), SHA (Secure Hash Algorithm — тут: 40-символьний ідентифікатор коміту), URL (Uniform Resource Locator — адреса), SLO (Service Level Objective — ціль рівня сервісу), RPO/RTO (Recovery Point / Recovery Time Objective — скільки даних можна втратити і скільки продукт може не працювати), UAT (User Acceptance Testing — приймальне тестування), CI (continuous integration — автоматичні перевірки кожної зміни), PR (pull request — запит на злиття змін), MCP (Model Context Protocol — спосіб дати агенту інструменти зовнішнього сервісу).

## Дані

- Роль: pm
- Команда: therapy-scheduling
- GitHub-логін: HryhoriiHaponiukQuitCode
- Ваше репо: https://github.com/HryhoriiHaponiukQuitCode/therapy-scheduling-spec
- SHA: 6bb583127fc750cebc4ac5b1429b6441e58625a7
- Репо вимог PM: https://github.com/HryhoriiHaponiukQuitCode/therapy-scheduling-spec
- Прод-URL: —
- Staging-URL: —

## PM

### Операційні вимоги (трек A)

- Сховище: docs/operations.md
- Операційні вимоги: https://github.com/HryhoriiHaponiukQuitCode/therapy-scheduling-spec/blob/6bb583127fc750cebc4ac5b1429b6441e58625a7/docs/operations.md
- SLO:
  - SLO-1: працівник практики відкриває застосунок, входить і бачить свої дані — ≥ 95% прогонів `smoke` на прод зелені за 28 днів — історія workflow `smoke` у GitHub Actions репо розробника (після кожного випуску й щодня) — бюджет 5%, ≈ 2 червоні прогони з ~40.
  - SLO-2: помічник правильно заповнює чернетку картки з типового звернення — у кожному прогоні 10 еталонних звернень (GC-01…GC-10) ≥ 8 правильних — звіт прогону в репо розробника, щотижня й перед випуском, що змінює помічника — бюджет 2 з 10; стан «assistant unavailable» при вичерпаному ліміті не рахуємо (штатний, AC-INTAKE-08).
  - SLO-3: про збій на проді команда дізнається раніше за працівників — від поломки до алерту ≤ 15 хв у 100% інцидентів — T1 − T0 у postmortem — бюджет 0 (кожне порушення — дія в postmortem).
- Матриця серйозності: SEV1–3, по 2 приклади з нашого продукту (пауза бази проду 23–25.11, терапевт бачить чужі картки; «assistant unavailable», не зберігається статус страхування; зламаний staging у дрілах 22.11 і 25.11, хибна тривога про прод), хто реагує і як швидко: https://github.com/HryhoriiHaponiukQuitCode/therapy-scheduling-spec/blob/6bb583127fc750cebc4ac5b1429b6441e58625a7/docs/operations.md#2-матриця-серйозності-sev13
- RPO і RTO: RPO — не більше 1 доби змін; на Supabase Free копій немає, тож після збою бази відновлювати нічого (для курсу прийнятно: дані синтетичні). RTO — 4 год у робочий час; відкат і Resume project — хвилини, але дріл 25.11 показав, що розбір може стояти годинами.
- Хто отримує алерт: Telegram-група алертів кожного розробника (червоний `smoke` прод і staging): розробник цього проду й PM — станом на 2026-11-30 PM у групах двох розробників з чотирьох, решта — відкрита дія; помилки сервера — трекер розробника (Sentry чи `onRequestError` → та сама група).
- Після курсу: пауза — лишаємо безкоштовні тарифи для показу й будимо базу перед кожним показом; справжніх даних без Pro і резервних копій не вносимо.

### Приймання релізу (трек B)

- Сценарій demo day для UAT: планувальник входить → вставляє текст звернення й отримує чернетку картки → перевіряє поля й створює картку → позначає статус страхування «Verified» → утримує вільний слот терапевта за клієнтом → підтверджує утримання → терапевт входить і бачить підтверджений сеанс і лише своїх клієнтів (https://github.com/HryhoriiHaponiukQuitCode/therapy-scheduling-spec/blob/6bb583127fc750cebc4ac5b1429b6441e58625a7/docs/demo-day.md#1-сценарій-показу-з-часом)
- UAT на staging:
  - @maryan-qc: staging https://therapy-scheduling-git-staging-mandrushchak-4349s-projects.vercel.app, сценарій ✅, підпис https://github.com/maryan-qc/therapy-scheduling/issues/75#issuecomment-7175074613
  - @SnatchPlay: staging https://therapy-scheduling-git-staging-snatchplays-projects.vercel.app, сценарій ✅, підпис https://github.com/SnatchPlay/therapy-scheduling/pull/102#issuecomment-7185938555
  - @pavmys: staging https://therapy-scheduling-git-staging-pavlom2901-9007s-projects.vercel.app, сценарій ✅, підпис https://github.com/pavmys/therapy-scheduling/pull/80#issuecomment-7280859347 (перший прогін 26.11 виявив, що staging пише в базу проду, — після виправлення окрема база підтверджена: клієнт зі staging на проді відсутній)
  - @markkern-hyra: staging https://therapy-scheduling-git-staging-mkernytskyi-8489s-projects.vercel.app, сценарій ✅, підпис https://github.com/markkern-hyra/therapy-scheduling/pull/61#issuecomment-7280928683
- Відхилення від вимог: відхилень у продукті немає (усі 7 кроків пройшли на staging усіх чотирьох розробників: @maryan-qc, @SnatchPlay, @pavmys, @markkern-hyra). Відхилення середовища в @pavmys (staging на базі проду, потім без слотів) повідомлено розробнику в чаті й виправлено до підпису; дрібниці про повідомлення успіху — у підписах
- Розбір postmortem і runbook:
  - @maryan-qc: https://github.com/maryan-qc/therapy-scheduling/pull/73#issuecomment-7174684592
  - @SnatchPlay: https://github.com/SnatchPlay/therapy-scheduling/pull/100#issuecomment-7174684081
  - @pavmys: https://github.com/pavmys/therapy-scheduling/pull/80#issuecomment-7277762758
  - @markkern-hyra: не прийнято: postmortem не надходив, 2026-11-30
- Повідомлення клієнту про інцидент: https://github.com/HryhoriiHaponiukQuitCode/therapy-scheduling-spec/blob/6bb583127fc750cebc4ac5b1429b6441e58625a7/docs/incident-message.md — за postmortem @SnatchPlay (дріл 22.11 на staging)

### Готовність до demo day і вартість (трек C)

- Чекліст demo day: https://github.com/HryhoriiHaponiukQuitCode/therapy-scheduling-spec/blob/6bb583127fc750cebc4ac5b1429b6441e58625a7/docs/demo-day.md
- Точки відмови з планом Б: прод не відкривається, база на паузі, вичерпано ліміт моделей чи модель не відповідає, помічник склав неправильну чернетку, утримання прострочилось чи слот зайнятий, інтернет у залі не працює
- Записка про вартість: https://github.com/HryhoriiHaponiukQuitCode/therapy-scheduling-spec/blob/6bb583127fc750cebc4ac5b1429b6441e58625a7/docs/cost-note.md
- Цифри станом на: 09.11.2026 (Supabase Branching — 17.11.2026); перевірено 25.11.2026

## Розробник

У команді я і PM, і розробник своєї реалізації: одна людина й один логін, тому файл здачі один (роль у «Даних» — `pm`).
Нижче — моя здача як розробника. Посилання ведуть у репо розробника на коміт `main` на момент здачі, і він же стоїть під тегом `v1.0.0`:

- Репо розробника: https://github.com/HryhoriiHaponiukQuitCode/therapy-scheduling
- SHA: 24be47b7318f76a5918288eef077665ce777e2e9
- Прод-URL: https://therapy-scheduling-two.vercel.app
- Staging-URL: https://therapy-scheduling-git-staging-hryhorii-haponiuk-s-projects.vercel.app

### D0 — умова прийняття

- `/api/health`: https://therapy-scheduling-two.vercel.app/api/health — `"sha":"24be47b7318f76a5918288eef077665ce777e2e9"`, `"db":"ok"`
- Зелений прогін `smoke` на `main`: https://github.com/HryhoriiHaponiukQuitCode/therapy-scheduling/actions/runs/46501617843 (подія `status` на `24be47b`, job `prod`)
- `accounts.zip` на SHA: https://github.com/HryhoriiHaponiukQuitCode/therapy-scheduling/blob/24be47b7318f76a5918288eef077665ce777e2e9/accounts.zip
- Ролі тестових акаунтів: адміністратор — admin@example.test, admin1@example.test, pm-admin@example.test; планувальник — scheduler1@example.test, scheduler2@example.test, pm-scheduler@example.test; терапевт — therapist1@example.test, therapist2@example.test, pm-therapist@example.test; без ролі — newuser1@example.test (ці самі акаунти є в базі проду й у базі staging)
- Версія `next`: next@16.4.6

### Середовища й реліз (трек A)

- Гілка `staging`: https://github.com/HryhoriiHaponiukQuitCode/therapy-scheduling/tree/staging
- Зміни з `main` у `staging`: лише fast-forward (`git merge --ff-only`, runbook розділ 6); остання — `staging` = https://github.com/HryhoriiHaponiukQuitCode/therapy-scheduling/commit/24be47b7318f76a5918288eef077665ce777e2e9
- Змінна лише для гілки `staging`: `APP_ENV` (Preview → гілка `staging`) — поле `appEnv: "staging"` у `/api/health` staging; на інших preview — `null` (прогін 46498231684 нижче)
- Проєкт Supabase для staging: `therapy-scheduling-staging`; supabaseRef staging: `fawhzyiplnqbqpdegbbu` (eu-west-1); supabaseRef проду: `jgrorsssbxzetijigwtx` (eu-central-1)
- Міграції в базу staging через CI: https://github.com/HryhoriiHaponiukQuitCode/therapy-scheduling/actions/runs/46501544706 — job `db-deploy-staging`: «Ціль міграцій: проєкт fawhzyiplnqbqpdegbbu (staging)», крок «Apply migrations» — success; `db-deploy` (прод) чекає на нього (`needs`). Файл: https://github.com/HryhoriiHaponiukQuitCode/therapy-scheduling/blob/24be47b7318f76a5918288eef077665ce777e2e9/.github/workflows/ci.yml#L129
- Workflow smoke деплою: https://github.com/HryhoriiHaponiukQuitCode/therapy-scheduling/blob/24be47b7318f76a5918288eef077665ce777e2e9/.github/workflows/smoke.yml — job `deploy` бере адресу з `client_payload.url`, `scripts/smoke.mjs` додає заголовок `x-vercel-protection-bypass` із секрету `VERCEL_AUTOMATION_BYPASS_SECRET`
- Зелений smoke на деплой staging: https://github.com/HryhoriiHaponiukQuitCode/therapy-scheduling/actions/runs/46502047278 — `"appEnv":"staging"`, `"supabaseRef":"fawhzyiplnqbqpdegbbu"`, `"db":"ok"`, коміт `24be47b`
- Smoke на деплой одного PR-preview: https://github.com/HryhoriiHaponiukQuitCode/therapy-scheduling/actions/runs/46498231684 — preview PR #81, `"supabaseRef":"fawhzyiplnqbqpdegbbu"` (база staging, не прод), `"appEnv":null`
- Доступ PM до staging: Vercel Authentication — Standard Protection (прод відкритий, preview і staging — лише для членів команди Vercel); PM — член команди, входить через Vercel; для зовнішньої людини — Share-посилання: https://github.com/HryhoriiHaponiukQuitCode/therapy-scheduling/blob/24be47b7318f76a5918288eef077665ce777e2e9/docs/runbook.md#де-що
- Реліз `v1.0.0`: https://github.com/HryhoriiHaponiukQuitCode/therapy-scheduling/releases/tag/v1.0.0
- Нотатки за категоріями: https://github.com/HryhoriiHaponiukQuitCode/therapy-scheduling/blob/24be47b7318f76a5918288eef077665ce777e2e9/.github/release.yml — «Нове для користувачів», «Виправлення», «Безпека й залежності», «Експлуатація», «Документація»; оновлення вимог — `skip-release-notes`
- Прод на тегу: SHA тегу `v1.0.0` = `24be47b7318f76a5918288eef077665ce777e2e9` = `sha` у `/api/health` проду
- Приймання PM перед тегом: https://github.com/HryhoriiHaponiukQuitCode/therapy-scheduling/issues/82#issuecomment-7290404966 (PM і розробник — одна людина; коментар опублікував агент на прохання PM, це позначено в самому коментарі)

### Сигнали (трек B)

- Крок алерту: https://github.com/HryhoriiHaponiukQuitCode/therapy-scheduling/blob/24be47b7318f76a5918288eef077665ce777e2e9/.github/workflows/smoke.yml#L92-L117 (job `prod`) і #L156 (job `deploy`) — `if: failure()`, токен і chat id із Secrets; без них — `::warning`, smoke не ламається
- Навмисно червоний прогін: https://github.com/HryhoriiHaponiukQuitCode/therapy-scheduling/actions/runs/46497239057 (дріл: хибний ключ на staging, «Алерт надіслано в Telegram.»); ще ручний прогін на staging до створення домену — https://github.com/HryhoriiHaponiukQuitCode/therapy-scheduling/actions/runs/46489385104 (404, алерт надіслано)
- Знімок алерту: https://github.com/HryhoriiHaponiukQuitCode/therapy-scheduling/blob/2f420bc63d96b3ec9bb0aaebb8b5a8ecd5e258f9/docs/ops/telegram-alert-smoke.png — «ЧЕРВОНИЙ SMOKE»: що впало (workflow `smoke`, job), середовище, адреса, коміт і посилання на прогін; chat id і токена на знімку немає (знімки — у гілці `ops/evidence`, не в `main`, щоб прод лишався на тегу `v1.0.0`)
- Хто отримує алерт: Telegram-група алертів проєкту — черговий розробник і PM (одна людина); `smoke` і `onRequestError` пишуть туди ж
- Трекер помилок: власний `onRequestError` → Telegram: https://github.com/HryhoriiHaponiukQuitCode/therapy-scheduling/blob/24be47b7318f76a5918288eef077665ce777e2e9/src/instrumentation.ts
- Дані моделі в трекері: без заголовків, cookie і тексту запиту — https://github.com/HryhoriiHaponiukQuitCode/therapy-scheduling/blob/24be47b7318f76a5918288eef077665ce777e2e9/src/instrumentation.ts#L12 (надсилаємо лише маршрут, назву помилки, digest, рядки стеку, деплой)
- Подія навмисної помилки: https://github.com/HryhoriiHaponiukQuitCode/therapy-scheduling/blob/2f420bc63d96b3ec9bb0aaebb8b5a8ecd5e258f9/docs/ops/telegram-server-error-staging.png — «ПОМИЛКА СЕРВЕРА» з `onRequestError`: staging (гілка `staging`), маршрут `GET /api/ops/test-error`, `OpsTestError`, деплой і коміт `24be47b`, верхні рядки стеку
- Тестовий маршрут прибрано чи закрито: закрито — лише staging (`APP_ENV=staging`) і лише адміністратор, інакше 404: https://github.com/HryhoriiHaponiukQuitCode/therapy-scheduling/pull/67, код https://github.com/HryhoriiHaponiukQuitCode/therapy-scheduling/blob/24be47b7318f76a5918288eef077665ce777e2e9/src/app/api/ops/test-error/route.ts#L13, тест `tests/ops-test-error.test.ts`
- Журнал `llm.call`: https://github.com/HryhoriiHaponiukQuitCode/therapy-scheduling/blob/24be47b7318f76a5918288eef077665ce777e2e9/src/lib/ai/llm-log.ts — модель, затримка, токени (вхід/вихід), стан, fallback, версія промпту, id запиту, маршрут; виклик — `src/lib/intake.ts` (помічник картки клієнта)
- Тест «без тексту користувача»: https://github.com/HryhoriiHaponiukQuitCode/therapy-scheduling/blob/24be47b7318f76a5918288eef077665ce777e2e9/tests/llm-log.test.ts і зелений CI на `main`: https://github.com/HryhoriiHaponiukQuitCode/therapy-scheduling/actions/runs/46501544706

### Інцидент-дріл (трек C)

- Сценарій: хибне значення `NEXT_PUBLIC_SUPABASE_PUBLISHABLE_KEY` лише для Preview → гілка `staging` (явно фальшиве, не справжній ключ) + Redeploy `staging`. Без міграцій і без видалення даних; прод і база проду не зачеплені
- Сигнал і час: червоний smoke https://github.com/HryhoriiHaponiukQuitCode/therapy-scheduling/actions/runs/46497239057 — поломаний деплой Ready о 19:37:15 UTC, алерт о 19:37:31 UTC: від поломки до алерту 16 с. Дріл знайшов і непланову ваду: хибний алерт про прод о 19:39:08 (https://github.com/HryhoriiHaponiukQuitCode/therapy-scheduling/actions/runs/46497226019)
- Профіль «лише пропонує»: https://github.com/HryhoriiHaponiukQuitCode/therapy-scheduling/blob/24be47b7318f76a5918288eef077665ce777e2e9/.claude/settings.incident.json (режим `plan`; `Edit`/`Write`, деплой, відкат, Promote, зміна змінних, `git push` заборонені; інструменти запису MCP Vercel і Supabase — поіменно) і загальний https://github.com/HryhoriiHaponiukQuitCode/therapy-scheduling/blob/24be47b7318f76a5918288eef077665ce777e2e9/.claude/settings.json
- MCP-конфіг: https://github.com/HryhoriiHaponiukQuitCode/therapy-scheduling/blob/24be47b7318f76a5918288eef077665ce777e2e9/.mcp.incident.json — Vercel `https://mcp.vercel.com` і Supabase з `read_only=true` і `project_ref=${SUPABASE_PROJECT_REF}` (на дрілі — ref staging), без токенів. Розбір ішов неінтерактивно (`claude -p`), тому обидва MCP були `needs-auth`: агент працював з прогонами GitHub Actions, `git` і кодом (записано в заголовку стенограми й у runbook)
- Стенограма розбору: https://github.com/HryhoriiHaponiukQuitCode/therapy-scheduling/blob/24be47b7318f76a5918288eef077665ce777e2e9/docs/incidents/2026-11-30-staging-publishable-key-rca.md — дослівно, із заголовком; спроба агента записати файл отримала відмову
- Виправлення людиною, не агентом розбору: розробник видалив перевизначення змінної у Vercel і зробив fast-forward `staging` (основна сесія Claude Code за вказівкою розробника, не профіль «лише пропонує»); smoke staging зелений — https://github.com/HryhoriiHaponiukQuitCode/therapy-scheduling/actions/runs/46499426254 (19:49:38 UTC, відновлення за 12 хв 7 с від алерту). Хибний алерт про прод — https://github.com/HryhoriiHaponiukQuitCode/therapy-scheduling/pull/81
- Postmortem: https://github.com/HryhoriiHaponiukQuitCode/therapy-scheduling/blob/24be47b7318f76a5918288eef077665ce777e2e9/docs/incidents/2026-11-30-staging-publishable-key.md
- Runbook: https://github.com/HryhoriiHaponiukQuitCode/therapy-scheduling/blob/24be47b7318f76a5918288eef077665ce777e2e9/docs/runbook.md
- Дія з postmortem → перевірка: https://github.com/HryhoriiHaponiukQuitCode/therapy-scheduling/pull/81 (посилається на дріл #77; postmortem посилається на PR) — тест `tests/smoke-workflow.test.ts` у job `app`: на старій умові 2 з 3 червоні, CI PR зелений https://github.com/HryhoriiHaponiukQuitCode/therapy-scheduling/actions/runs/46498194210
- Розбір PM: не надходило (PM і розробник — одна людина)

### Ланцюг постачання (трек D)

- `dependabot.yml`: https://github.com/HryhoriiHaponiukQuitCode/therapy-scheduling/blob/24be47b7318f76a5918288eef077665ce777e2e9/.github/dependabot.yml — npm і github-actions, щотижня, cooldown 7 днів (мажорні — 30), групи; без мажорних оновлень стеку з AGENTS.md
- Dependabot запускався: https://github.com/HryhoriiHaponiukQuitCode/therapy-scheduling/pull/80 (група npm-minor-and-patch, 18 оновлень); закритий https://github.com/HryhoriiHaponiukQuitCode/therapy-scheduling/pull/71 (ERESOLVE) → закріплення в https://github.com/HryhoriiHaponiukQuitCode/therapy-scheduling/pull/76
- `.npmrc`: https://github.com/HryhoriiHaponiukQuitCode/therapy-scheduling/blob/24be47b7318f76a5918288eef077665ce777e2e9/.npmrc — `min-release-age=7`
- Дії за SHA: https://github.com/HryhoriiHaponiukQuitCode/therapy-scheduling/blob/24be47b7318f76a5918288eef077665ce777e2e9/.github/workflows/smoke.yml#L77 — `uses: actions/checkout@3d3c42e5aac5ba805825da76410c181273ba90b1 # v7.0.1` (так само в усіх workflow)
- Push protection і CodeQL: push protection увімкнено (Settings → Code security); CodeQL (default setup) на `main`: https://github.com/HryhoriiHaponiukQuitCode/therapy-scheduling/actions/runs/46501542792
- `next` ≥ 16.4.5: https://github.com/HryhoriiHaponiukQuitCode/therapy-scheduling/pull/65 — next 16.4.6, злитий, CI зелений

## Бонус

—
