# Configuring Settings

The Settings page allows you to customize how Variable Tester v2 conducts experiments. Understanding these settings helps you tailor the application to your specific research needs.

## ⚙️ Accessing Settings

### From the Main Menu

1. Launch Variable Tester v2
2. Click **"Settings"** button in the main menu
3. The Settings page will open

---

## 🎛️ Settings Overview

> ![Settings page showing all options](https://80113hunterhsu.github.io/variable-tester-v2/img/pages-settings.png)

The Settings page displays all configurable parameters. Changes are **automatically saved** after a short delay (you'll see a notification message).

### Settings Persistence

- Settings are saved to the application's configuration file
- They persist across application restarts
- Each experiment records which settings were active at the time (visible in Results)

---

## 📊 Available Settings

### 1. Update Interval

**Type:** Number input (milliseconds)

**Default:** `1000` (1 second)

**Range:** 100ms to 10000ms (0.1 to 10 seconds)

#### What It Does

Controls how frequently the application captures and saves the current score during an experiment.

#### Examples

- **1000ms (1 second):** Score is recorded once per second
- **500ms (0.5 seconds):** Score is recorded twice per second (more data points)
- **2000ms (2 seconds):** Score is recorded every 2 seconds (fewer data points)

#### When to Change

**Use shorter intervals (500ms - 1000ms) when:**
- Variables change rapidly
- High temporal resolution is needed
- Short videos where detail matters

**Use longer intervals (2000ms - 5000ms) when:**
- Variables change slowly
- Long videos where too many data points would be overwhelming
- Reducing file size/data volume

#### Considerations

- Shorter intervals = More data points = Larger files
- Longer intervals = Less granular data = Might miss rapid changes

**Recommended:** Keep the default 1000ms unless you have a specific reason to change.

---

### 2. Use Notify Sound

**Type:** Toggle switch (ON/OFF)

**Default:** `ON` (enabled)

#### What It Does

When enabled, plays an audio notification when the score hasn't been updated for a certain period during an experiment.

#### Purpose

Helps remind the experimenter to continue adjusting scores during long or monotonous video sections.

#### When to Change

**Turn OFF when:**
- The notification sound is distracting
- You prefer silent operation
- Recording audio from the experiment

**Keep ON when:**
- Conducting long experiments
- Need reminders during slow video sections
- Learning to use the application

---

### 3. Notify Sound Volume

**Type:** Range slider (0-100)

**Default:** `10`

**Range:** 0 (muted) to 100 (maximum)

#### What It Does

Controls the volume of the notification sound when "Use Notify Sound" is enabled.

#### When to Change

- Adjust based on your environment's noise level
- Lower if sound is too loud or startling
- Increase if you're not hearing notifications

**Note:** This only affects the notification sound, not video audio.

---

### 4. Reset Unit

**Type:** Number input (points)

**Default:** `1`

**Range:** 1 to 5 (typically)

#### What It Does

Determines how many points the score decreases by during each auto-reset step.

#### Auto-Reset Behavior

When you stop adjusting the score:
1. After **Reset Timeout**, the reset begins
2. Every **Reset Interval**, the score decreases by **Reset Unit**
3. This continues until the score reaches 0

#### Examples

If current score is 5:
- **Reset Unit = 1:** Score goes 5 → 4 → 3 → 2 → 1 → 0 (5 steps)
- **Reset Unit = 2:** Score goes 5 → 3 → 1 → 0 (3 steps)

#### When to Change

**Use larger units when:**
- You want faster return to baseline
- Measuring variables that quickly return to neutral

**Use smaller units when:**
- You want gradual, smooth reset
- More realistic decay patterns

---

### 5. Reset Timeout

**Type:** Number input (milliseconds)

**Default:** `1000` (1 second)

**Range:** 500ms to 5000ms

#### What It Does

The amount of time after your last score adjustment before the auto-reset process begins.

#### Examples

- **1000ms:** Reset starts 1 second after you stop adjusting
- **2000ms:** Reset starts 2 seconds after you stop adjusting

#### When to Change

**Use shorter timeout when:**
- Variables naturally return to baseline quickly
- Simulating rapid decay

**Use longer timeout when:**
- Variables persist longer
- You need more time between manual adjustments

---

### 6. Reset Interval

**Type:** Number input (milliseconds)

**Default:** `1000` (1 second)

**Range:** 100ms to 5000ms

#### What It Does

The time between each step of the auto-reset process (how fast the score decreases).

#### Examples

With Reset Unit = 1:
- **Reset Interval = 1000ms:** Score decreases by 1 every second
- **Reset Interval = 500ms:** Score decreases by 1 every 0.5 seconds (faster reset)

#### When to Change

**Use shorter intervals when:**
- Variables decay quickly in reality
- You want rapid return to baseline

**Use longer intervals when:**
- Variables fade slowly
- More gradual decay is realistic

---

### 7. Is Bidirectional

**Type:** Toggle switch (ON/OFF)

**Default:** `ON` (enabled)

#### What It Does

Determines whether scores can be **negative** or only **zero and positive**.

#### Bidirectional Enabled (ON)

- Scores can go **negative**
- Example range: -5 to +5

**Use for variables with opposite poles:**
- Emotional Valence: negative = sad, positive = happy
- Agreement: negative = disagree, positive = agree
- Temperature Perception: negative = cold, positive = hot

#### Bidirectional Disabled (OFF)

- Scores stay at **0 or positive**
- Example range: 0 to 5
- Score cannot go below zero

**Use for variables that are only positive or neutral:**
- Interest Level: 0 = none, 5 = maximum (no "negative interest")
- Attention: 0 = none, 5 = full (no "negative attention")
- Volume Perception: 0 = silent, 5 = loud

#### When to Change

Consider the nature of your variable:

- **Variables with opposites** → Enable bidirectional
- **Variables with only magnitude** → Disable bidirectional

---

### 8. Max Score

**Type:** Number input

**Default:** `5`

**Range:** -10 to 100 (varies)

#### What It Does

Sets the maximum score value.

#### Bidirectional OFF

- Range is **0 to Max Score**
- Example: Max Score = 5 means range of 0-5

#### Bidirectional ON

- Range is **-Max Score to +Max Score**
- Example: Max Score = 5 means range of -5 to +5
- Example: Max Score = 10 means range of -10 to +10

#### When to Change

**Use larger max scores when:**
- You need finer granularity (0-10 or 0-100 scale)
- Your scoring system requires wider range

**Use smaller max scores when:**
- Simpler scales are easier to judge (0-3 or 0-5)
- Reducing cognitive load on experimenter

#### Common Scales

| Max Score | Range (Non-Bidirectional) | Range (Bidirectional) | Use Case              |
| --------- | ------------------------- | --------------------- | --------------------- |
| 3         | 0-3                       | -3 to +3              | Simple scales         |
| 5         | 0-5                       | -5 to +5              | Most common (default) |
| 10        | 0-10                      | -10 to +10            | More granular         |
| 100       | 0-100                     | -100 to +100          | Percentage-based      |

---

## 💾 Saving Settings

### Auto-Save

Settings are **automatically saved** when you change them:

1. Make a change to any setting
2. Wait 1-2 seconds
3. You'll see a confirmation message (e.g., "Settings saved")

**No manual save button needed!**

### Confirmation

Look for visual feedback:
- Success message: "Settings saved successfully"
- Icon change or color indicator
- Toast notification

---

## 🔄 Resetting to Defaults

If you want to return all settings to their original default values:

### Reset Process

1. Look for a **"Reset to Defaults"** button (usually at bottom of Settings page)
2. Click the button
3. Confirm the action when prompted
4. All settings will revert to defaults

> **⚠️ Warning:** This cannot be undone. Write down your custom settings before resetting if you might want them back.

---

## 💡 Tips for Choosing Settings

### Before Your First Experiment

1. **Start with defaults** - They work well for most cases
2. **Run a test** - Conduct a practice experiment to see how settings feel
3. **Adjust incrementally** - Change one setting at a time to see effects
4. **Document your choices** - Write down why you chose specific settings for your research

### During Research

- **Keep settings consistent** across related experiments for valid comparisons
- **Document settings** in your research notes/methodology
- **Export settings** with data for future reference

### Testing Settings

To test how settings affect experiments:

1. Run a short test experiment with default settings
2. Review the results
3. Adjust settings
4. Run the same test again
5. Compare the difference

---

## 📋 Settings Checklist

Before conducting real experiments, verify:

- ✅ Update Interval appropriate for video length
- ✅ Bidirectional matches your variable type
- ✅ Max Score matches your scoring scale
- ✅ Reset behavior matches variable characteristics
- ✅ Notify sound configured to preference
- ✅ Settings tested with practice run

---

## 📚 Related Topics

- **[Conducting an Experiment](Conducting-an-Experiment)** - See how settings affect experiments
- **[Getting Started](Getting-Started)** - Introduction to settings
- **[Troubleshooting](Troubleshooting#settings-issues)** - Fix settings problems

---

*Last Updated: November 2025*