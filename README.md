<h1 align="center">HabitPulse</h1>

<p align="center">A mobile habit tracker with two ways to log progress.<br />Tap once to add a positive action. Hold for one second to record a slip and restart the timer.</p>

<p align="center">English · فارسی · Русский</p>

<p align="center">
<img src="docs/images/welcome.png" width="39%" alt="HabitPulse welcome screen with the two logging modes" />
<img src="docs/images/today.png" width="39%" alt="Daily dashboard with a seven-day chart and a running timer" />
</p>

<p align="center"><sub>Welcome and daily dashboard · Local sample account on a mobile viewport</sub></p>

## Track a routine

| Goal | Interaction | What to watch |
| --- | --- | --- |
| Read fifteen pages a day | Tap after each page | Progress toward the daily target |
| Cut down on late-night sweets | Hold to record a slip | Elapsed time since the last entry |
| Share one goal | Open a habit’s report link | The individual report, separate from the dashboard |

The dashboard supports English and Persian, a four-digit PIN and a seven-day activity chart. Anyone with a live report link can read that report. Revoke it when you finish sharing.

## Local demo

Use PHP 8 with PDO SQLite. Start with an empty data directory and a local test account. The following commands copy only the app files needed for the web demo.

```sh
git clone https://github.com/Daronely/Habit-Pulse.git
cd Habit-Pulse
demo_dir="$(mktemp -d)"
cp -R index.php main.php report.php manifest.json img "$demo_dir/"
php -S 127.0.0.1:3033 -t "$demo_dir"
```

Open [HabitPulse](http://127.0.0.1:3033/), register, set a PIN and add a habit. The app creates its SQLite database on first use. The browser loads Tailwind and web fonts from external hosts.

> [!IMPORTANT]
> Keep the development server on localhost. Before public deployment, keep databases, backups and logs outside the public document root or block HTTP access to them.

## فارسی

<p dir="rtl">برای ثبت عادت مثبت یک بار بزن. برای ثبت لغزش، دکمه را یک ثانیه نگه دار تا تایمر دوباره شروع شود. در صفحهٔ هر عادت می‌توانی گزارش همان مورد را به اشتراک بگذاری و بعداً دسترسی را لغو کنی.</p>

## Русский

Одно нажатие добавляет полезное действие. Чтобы отметить срыв и перезапустить таймер, удерживайте кнопку одну секунду. Для каждой привычки можно создать и позже отозвать отдельную ссылку на отчёт.

[Sign-in page](index.php) · [Dashboard](main.php) · [Shared report](report.php) · [Web manifest](manifest.json)
