# bots-cron

Бесплатное расписание для ботов Халяль Инвест и Дивиденды (они работают на Vercel без сервера).
GitHub Actions по расписанию вызывает `https://<app>.vercel.app/cron/<job>` с секретом `CRON_KEY`:

| Задача | Когда (МСК) |
|---|---|
| div/scan | каждые 10 мин, 06:00-23:50 |
| halal/scan | каждые 15 мин |
| div/refresh | 02:30 |
| halal/refresh | 03:40 |
| halal/weekly | пн 09:00 |

Запустить вручную: Actions → cron → Run workflow → `halal/scan`.
