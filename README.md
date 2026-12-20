# Voice Changer Telegram Bot

A Telegram bot that turns typed text or a user's own voice message into a voice message spoken in a different voice, using the ElevenLabs API.

## About

I built this bot as a commercial product for a client, and it reached **7,000+ users**. A user picks a voice and one of two modes:

- **Text:** type a message and get it back as a Telegram voice message.
- **Voice:** record a voice message and get the same speech back in the target voice. This mode keeps intonation, pauses and background noise.

The product runs on a freemium model: free daily attempts, extra attempts for inviting friends, and unlimited premium plans. The operator manages the whole service from an admin panel inside Telegram, including rotating the ElevenLabs API key without a redeploy.

The bot's interface is in Russian, because the client's audience was Russian-speaking. The code, comments and this README are in English.

## Features

**For users**

- Text-to-speech (`eleven_multilingual_v2`) and speech-to-speech (`eleven_multilingual_sts_v2`) conversion, returned as native Telegram voice messages (Opus)
- 5 free attempts per day, reset at midnight in the configured time zone
- Referral program: a personal deep link, with +3 attempts for every new user who joins through it. Referral attempts don't expire, and the bot spends them only after the daily ones run out.
- Personal account: attempts left, total voices processed
- Premium ("unlimited") plans for 7, 14 or 30 days that lift both the attempt limits and the length limits

**For admins** (`/adminka` opens the panel; access is a database flag, see [First-time setup](#first-time-setup))

- Ban and unban users: `/ban <telegram_id> [days] [reason]`, `/unban <telegram_id>`. The bot notifies the banned user, and timed bans lift themselves.
- Grant premium for a period, `/premium <N>d <telegram_id>`, or grant and remove it from the panel
- Change the maximum voice length (seconds) and text length (characters) at runtime
- Swap the ElevenLabs API key and voice ID at runtime
- Check the remaining ElevenLabs character quota
- Broadcast any message (text, media, buttons) to every non-banned user, with delivery statistics
- Global user statistics
- A moderation chat that receives a copy of every processed voice, tagged with the user's ID and username

## How a voice request flows

```mermaid
flowchart TD
    U["Telegram user"] -->|"text or voice message"| D["aiogram Dispatcher<br/>(polling, private chats only)"]
    D --> MW["Outer middlewares<br/>new-user detection, user upsert + settings load,<br/>ban check with auto-unban, premium expiry"]
    MW --> R["Routers<br/>cancel, referral, admin, user"]
    R --> VM["Voice router middlewares<br/>ElevenLabs quota guard, attempts check"]
    VM --> H["Voice handler<br/>length limits, attempt accounting"]
    H -->|"text"| TTS["ElevenLabs text-to-speech"]
    H -->|"voice"| STS["ElevenLabs speech-to-speech"]
    TTS --> FF["pydub + ffmpeg<br/>MP3 to Opus"]
    STS --> FF
    FF -->|"voice message"| U
    FF -->|"copy"| MOD["Moderation chat"]

    MW <--> DB[("MySQL 8<br/>users, settings")]
    D <--> RS[("Redis<br/>FSM state")]
    SCH["APScheduler<br/>daily 00:00"] -->|"reset free attempts"| DB
```

1. Every update passes through outer middlewares. They record whether the user is new (for referrals), upsert the user's profile, load the runtime settings, drop updates from banned users (and lift bans that have expired), and remove expired premium.
2. The conversation is a small finite-state machine (choose voice, then mode, then send content), stored in Redis.
3. Before any conversion, the voice router's middlewares check the remaining ElevenLabs character quota and the user's attempts.
4. The handler enforces the length limits: the character count for text, and the Opus duration (read with mutagen) for voice. It then calls ElevenLabs, converts the MP3 result to Opus with pydub and ffmpeg, replies with a voice message and posts a copy to the moderation chat.

## Engineering decisions

- **Middleware pipeline for cross-cutting rules.** User tracking, bans, premium expiry, quota checks and attempt checks are aiogram middlewares, not code repeated in each handler. Global checks run as outer middlewares on the dispatcher; the expensive ones (an ElevenLabs API call) are scoped to the voice router only.
- **Runtime configuration in the database.** The API key, voice ID, length limits and moderation chat live in a `settings` table that admins edit from Telegram. Rotating an exhausted API key or switching voices doesn't need a redeploy.
- **Quota guard.** Before each conversion the bot checks the remaining ElevenLabs character quota. Below a threshold, users get a "maintenance" message instead of a failed request, and every admin gets an alert.
- **Lazy expiry.** Bans and premium plans are checked for expiry when the user next interacts, so they need no per-user scheduled jobs. The scheduler has one job: the daily reset of free attempts.
- **Two attempt pools.** Daily attempts reset; referral attempts persist, and the bot spends them only after the daily ones. Inviting friends therefore pays off over time.
- **Rate-limit-aware broadcasts.** Newsletters use `copy_message` (any content type), pace sends, retry after `TelegramRetryAfter`, and mark users who blocked the bot as inactive. The admin gets a sent / failed / duration summary.
- **Persistent FSM.** Conversation state lives in Redis, so a restart doesn't drop users mid-flow.
- **Extensible plans and limits.** Subscription plans and limit types are small abstract classes with factories, so adding a plan or a limit type stays local.

## Tech stack

| Area | Tools |
| --- | --- |
| Language | Python 3.11 |
| Bot framework | aiogram 3 (routers, FSM, middlewares, filters, callback data, reply and inline keyboards) |
| Voice AI | ElevenLabs API (`elevenlabs` SDK, async client) |
| Audio | pydub + ffmpeg (MP3 to Opus), mutagen (duration of incoming voice) |
| Database | MySQL 8, SQLAlchemy 2 (async, `aiomysql`), Alembic |
| State | Redis (aiogram `RedisStorage`) |
| Scheduling | APScheduler (`AsyncIOScheduler`, cron trigger) |
| Deployment | Docker, Docker Compose (bot + MySQL + Redis) |

## Configuration

Create a `.env` file in the project root. Docker Compose passes it to all three services; the MySQL image reads its variables from it too. Names only, values are yours:

| Variable | Used by | Purpose |
| --- | --- | --- |
| `BOT_TOKEN` | bot | Bot token from @BotFather |
| `TIMEZONE` | bot | IANA time zone for the daily reset and dates, e.g. `Europe/Kyiv` |
| `REDIS_HOST` | bot | Redis host; `redis` with Docker Compose |
| `REDIS_PORT` | bot, redis | Redis port; also the port the Redis container listens on |
| `MYSQL_HOST` | bot | MySQL host; `db` with Docker Compose |
| `MYSQL_DATABASE` | bot, db | Database name; the MySQL image creates it on first start |
| `MYSQL_ROOT_PASSWORD` | bot, db | MySQL root password; the bot connects as `root` |
| `MYSQL_PORT` | db | Host port published for MySQL. The bot connects on MySQL's default port 3306, so leave this at `3306`. |

The ElevenLabs API key, voice ID, length limits and moderation chat ID aren't environment variables. They're stored in the database and set from the admin panel.

## Run with Docker

Requirements: Docker with the Compose plugin, a Telegram bot token, and an ElevenLabs account with an API key and a voice ID.

```bash
git clone https://github.com/h0pers/voice-changer-telegram-bot.git
cd voice-changer-telegram-bot
# create .env as described above
docker compose up -d db redis
```

### Database migrations

The repository doesn't include generated migration files. `bot/database/migrations/versions` is mounted as a Docker volume, so revisions persist between container runs. Once MySQL has started, generate and apply the initial schema:

```bash
docker compose run --rm bot alembic revision --autogenerate -m "initial schema"
docker compose run --rm bot alembic upgrade head
```

Repeat both commands after changing a model in `bot/database/models/`.

### First-time setup

The bot expects one row in `settings`, and admin rights are a flag on the user. Open a MySQL shell:

```bash
docker compose exec db sh -c 'mysql -uroot -p"$MYSQL_ROOT_PASSWORD" "$MYSQL_DATABASE"'
```

```sql
INSERT INTO settings (voice_api_key, voice_id, voice_seconds_limit, voice_text_characters_limit)
VALUES ('<elevenlabs-api-key>', '<voice-id>', 20, 300);
```

Start the bot, send it `/start` from your account, then make that account an admin:

```bash
docker compose up -d bot
```

```sql
UPDATE users SET is_admin = 1 WHERE telegram_id = <your-telegram-id>;
```

Then send `/adminka` to open the admin panel. From there, set the moderation chat: a group or channel where the bot is an admin.

## Project structure

```
bot/
├── main.py              Dispatcher, middleware registration, scheduler, polling
├── config.py            env reading, constants (attempts, referral bonus), UI texts
├── handlers/            routers: user/ (start, voice), admin/ (panel, ban, premium), referral, cancel
├── middleware/          user upsert, ban check, admin check, premium expiry, quota and attempts guards
├── misc/
│   ├── util.py          ElevenLabs calls, newsletter, admin notifications
│   └── subscription/    premium plan classes and factory
├── database/
│   ├── main.py          async engine and session factory
│   ├── models/          User, Settings (+ controllers)
│   ├── methods/         generic get / create / update helpers
│   └── migrations/      Alembic environment
├── schedule/user.py     daily attempts reset job
├── fsm/                 user and admin state groups
├── keyboards/           reply and inline keyboard builders
├── callback/            callback data factories
└── filters/             custom filters
run.py                   entry point
Dockerfile               Python 3.11 image with ffmpeg
docker-compose.yml       bot, MySQL 8, Redis
```

## Known limitations and next steps

- Premium purchases were handled by hand: the plan buttons point the user to the administrator, who grants premium with `/premium`. The plan classes are ready for a payment provider integration.
- No automated tests yet; the first candidates are the attempt accounting, the expiry middlewares and the audio conversion.
- Migrations are generated at deploy time instead of being committed to the repository.
- Database access is spread across model controllers and `misc/util.py`; a repository/service layer would make it easier to test.

## Author

[Dmytro Hryshchenko](https://github.com/h0pers)
