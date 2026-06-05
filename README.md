# sit

A tiny meditation timer for the terminal.

No accounts. No streaks. No notifications. No analytics.

Just a bell, some silence, and a reminder to return to the present moment.

## Why?

Modern meditation apps are powerful, but they often come bundled with features that can distract from the thing they were built for.

This project explores the opposite approach:

* One command
* One choice
* One bell at the start
* One bell at the end

That's it.

## Demo

```bash
$ sit

How many minutes do you want to reflect on today?

> 1
  5
  10
```

🔔

Silence.

🔔

```
We are all walking each other home.
```

## Requirements

* Bash
* gum
* afplay (macOS)

Install gum:

```bash
brew install gum
```

## Installation

```bash
git clone https://github.com/pain-in-the-bhat/meditate-cli.git
cd meditate-cli
chmod +x sit
```

Optional:

```bash
mv meditate-cli /usr/local/bin/
```

Now you can run:

```bash
sit
```

from anywhere.

## Philosophy

Computers are very good at demanding attention.

Sometimes they can also help create space.

This tool does not try to teach meditation, track progress, optimize mindfulness, or build habits.

It simply rings a bell and gets out of the way.

## Acknowledgements

The closing quote,

> "We are all walking each other home."

is attributed to Ram Dass.

