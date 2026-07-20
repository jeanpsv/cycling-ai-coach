# cycling-ai-coach

An AI Cycling Coach that connects directly to your [Intervals.icu](https://intervals.icu) account to analyze your training activities and push structured workouts and plans to your calendar.

## Features

- Fetches your activities, wellness (CTL/ATL/TSB), and athlete profile from Intervals.icu automatically on startup
- Analyzes power, heart rate, and performance metrics from real ride data
- Creates structured workouts with proper warm-up, main block, and cool-down steps
- Pushes training plans directly to your Intervals.icu calendar
- Understands periodization: Base, Build, Peak, Race, and Transition phases

## Setup

### 1. Install Kiro CLI

This agent runs inside [Kiro](https://kiro.dev). Make sure you have `kiro-cli` installed.

### 2. Configure credentials

Copy the example env file and fill in your Intervals.icu credentials:

```bash
cp .env.example .env
```

Edit `.env`:

```env
INTERVALS_ATHLETE_ID=i00000        # Your athlete ID from intervals.icu/settings
INTERVALS_API_KEY=your_api_key     # Your API key from intervals.icu/settings
```

To find your credentials:
- Go to [intervals.icu/settings](https://intervals.icu/settings)
- Your **Athlete ID** is shown at the top (format: `i12345`)
- Scroll to **API Key** to copy your key

### 3. Start the agent

```bash
kiro-cli chat --agent cycling-coach
```

Or from inside any Kiro chat session:

```
/agent cycling-coach
```

You can also use the keyboard shortcut **Ctrl+Shift+C** to switch to it instantly.

## What happens on startup

Every time the agent starts it automatically:

1. Reads your credentials from `.env`
2. Fetches your athlete profile (FTP, weight, power zones, HR zones)
3. Fetches the last 3 months of activities and wellness records (CTL/ATL/TSB)
4. Greets you with a fitness snapshot and training trend summary

## Usage examples

### Analyze your last activity
```
show me my last activity
```
```
analyze my ride from Saturday
```

### Create a single workout
```
create a 2h Z2 training for tomorrow
```
```
add a 1h sweet spot session on Friday
```

### Build a training week
```
create week base 1 plan starting today
```
```
build me a build phase week for next week
```

### Remove planned workouts
```
remove the planned workouts
remove tomorrow's workout
```

### Check your fitness
```
what's my current CTL and TSB?
how has my fitness trended over the last month?
```

### Refresh data
```
refresh my data
reload activities
```

## Project structure

```
cycling-ai-coach/
├── .env                  # Your credentials (not committed)
├── .env.example          # Credential template
├── .kiro/
│   └── agents/
│       ├── cycling-coach.md    # Agent definition (markdown format)
│       └── cycling-coach.json  # Agent definition (JSON format)
├── openapi-spec.json     # Intervals.icu API reference
├── plans/                # Local backup of generated training plans
└── README.md
```

## Notes

- `.env` is in `.gitignore` — your API key is never committed
- The agent uses the Intervals.icu native workout description format, so workouts display correctly with structured steps in the app
- Workout power targets are automatically calculated from your FTP on file in Intervals.icu
- If you update your FTP in Intervals.icu, ask the agent to "refresh" to pick up the new value
