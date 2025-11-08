# Conducting an Experiment

This comprehensive guide walks you through every step of conducting a proper variable testing experiment using Variable Tester v2.

## 📋 Before You Begin

### Checklist

Make sure you have:

- ✅ **Video file(s)** in MP4 format, tested and playing correctly
- ✅ **Subject information** ready (name/ID and what variable you're testing)
- ✅ **Settings configured** (if using non-default parameters)
- ✅ **Clear scoring criteria** defined for your variable
- ✅ **Quiet environment** free from distractions
- ✅ **Sufficient time** (video length + setup + review = total time)

### Define Your Scoring Scale and Range

Before starting, establish what each score means. For example:

**If measuring "Interest Level" (0 ~ 5 scale):**
- **0** = No interest, completely disengaged
- **1** = Minimal interest
- **2** = Slight interest
- **3** = Moderate interest
- **4** = High interest
- **5** = Completely engaged, maximum interest

**If measuring "Anxiety Level" (-5 ~ 5 scale):**
- **-5** = Extremely calm, no anxiety
- **-3** = Somewhat calm
- **0** = Neutral, neither anxious nor calm
- **+3** = Somewhat anxious
- **+5** = Extremely anxious, high distress

Scoring scales support both positive and negative polarities. You can choose whether or not to set it as a bidirectional scale in the settings.

---

## 🧪 Experiment Workflow Overview

The experiment follows these stages:

1. **Setup** - Enter subject and variable information
2. **Instructions** - Review guidelines with subject
3. **Video Selection** - Choose the video file
4. **Preview** - Verify correct video loaded
5. **Experiment** - Conduct the actual testing session
6. **Review** - Edit and verify scores
7. **Save** - Store experiment results

---

## Step 1: Start the Experiment

### From the Main Menu

1. Launch Variable Tester v2
2. Click **"Start"** button under the **Experiment** section
3. The experiment setup screen will appear

![Experiment start screen](https://80113hunterhsu.github.io/variable-tester-v2/img/pages-experiment.png)

---

## Step 2: Enter Subject Information

You'll be prompted to enter two pieces of information:

### Subject Name

**Purpose:** Identifies who is participating in this experiment

**Tips:**
- Use consistent naming for multiple experiments with the same person
- Keep names clear and searchable for later analysis

### Variable Name

**Purpose:** Identifies what you're measuring during this experiment

**Common Examples:** Anxiety, Interest Level, Emotional Response, Attention, Engagement, Happiness, Stress Level

**Tips:**
- Be specific and descriptive
- Use consistent variable names across related experiments
- Variable should match your scoring scale

![Subject information entry screen](https://80113hunterhsu.github.io/variable-tester-v2/img/pages-experiment-step-1.png)

### Action

- Fill in both fields
- Click **"Next"** to continue

---

## Step 3: Review Experiment Instructions

### Instructions Screen

This screen displays standardized instructions for the subject. The default instructions typically include:

- How to watch the video
- How the experimenter will record scores
- What to expect during the session

![Instructions screen](https://80113hunterhsu.github.io/variable-tester-v2/img/pages-experiment-step-2.png)

### Best Practices

| Experiment Type       | Recommendations                                                       |
| --------------------- | --------------------------------------------------------------------- |
| **In-Person**         | Read instructions aloud; allow clarifying questions; address concerns |
| **Self-Administered** | Ensure thorough reading; provide contact information for questions    |

### Action

- Click **"Next"** when ready to proceed
- Click **"Back"** to change subject information

---

## Step 4: Select Video File

### Video Selection Dialog

#### Select video from file browser
1. Click on the **"Choose Video"** area
2. A file browser dialog will open
3. Navigate to your video file location
4. Select your MP4 video file
5. Click **"Open"** to confirm

#### Drag and Drop
1. Open your file explorer/finder
2. Locate your MP4 video file
3. Drag the file into the **"Choose Video"** area

![Video selection dialog](https://80113hunterhsu.github.io/variable-tester-v2/img/pages-experiment-step-3.png)

### Video Requirements

| Requirement    | Details                                    |
| -------------- | ------------------------------------------ |
| **Format**     | MP4 (`.mp4` extension)                     |
| **Codec**      | H.264 recommended for best compatibility   |
| **Resolution** | Any resolution supported by your system    |
| **Length**     | No strict limit (consider subject fatigue) |
| **Audio**      | Optional (can have audio or be silent)     |

### Troubleshooting Video Issues

**If your video doesn't appear or play:**

1. **Check format:** Ensure it's MP4 format
2. **Test playback:** Try playing the video in a media player first
3. **Re-encode:** Use a tool like [HandBrake](https://handbrake.fr/) to convert to H.264 MP4
4. **File location:** Ensure the file isn't on a network drive or external drive that might disconnect

See **[Troubleshooting](Troubleshooting#video-playback-issues)** for more help.

### Action

- Select your video file
- Click **"Next"** to preview
- Click **"Back"** to return to instructions

---

## Step 5: Preview the Video

### Preview Screen

The selected video will load and play in preview mode.

![Video preview screen](https://80113hunterhsu.github.io/variable-tester-v2/img/pages-experiment-step-4.png)

**Pre-flight Checklist:**
- ✅ Correct video loaded
- ✅ Video plays smoothly
- ✅ Audio works (if video has audio)
- ✅ Video quality is acceptable
- ✅ No corruption or errors

### Controls

- **Play/Pause:** Control video playback
- **Volume:** Adjust audio level (if video has audio)
- **Fullscreen:** (Optional) View in fullscreen mode

### Action

- **If correct:** Click **"Next"** to begin
- **If wrong video:** Click **"Back"** to select a different file
- **To cancel:** Click on any link on the Navbar menu to exit current experiment session

---

## Step 6: Conduct the Experiment

This is the main experiment phase where you record scores in real-time.

### Experiment Screen Layout

![Active experiment screen with video and chart](https://80113hunterhsu.github.io/variable-tester-v2/img/pages-experiment-step-5.png)

The screen is divided into sections:

**Left Side:**
- **Video Player:** Displays the selected video
- **Playback Controls:** Pause/Resume if needed (usually run continuously)

**Right Side:**
- **Real-Time Chart:** Line graph showing score changes over time
- **Display Range Selector:** A bar that is manipulable to zoom in/out on specific time ranges, and drag to pan through the timeline

**Bottom:**
- **Score Buttons:** Horizontal array of buttons
- **Current Score:** Highlighted button showing current score

### Recording Scores

#### Score Control Methods

**Method 1: Mouse/Touch**
- Click the **+** button to increase score
- Click the **-** button to decrease score
- Click the array of Score Buttons to set specific score directly

**Method 2: Keyboard Shortcuts**
- Press **Right Arrow (→)** or **N** to increase score by 1 unit
- Press **Left Arrow (←)** or **V** to decrease score by 1 unit

#### How Scores Are Captured

The application captures your current score at regular intervals:

- **Default:** Every 1 second (1000ms)
- **Configurable:** Can be changed in Settings (e.g., every 500ms or 2000ms)

**You don't need to click rapidly** - just set the score to the current level, and it will be automatically recorded at each interval.

### Understanding the Chart

The real-time chart shows:

- **X-axis (Horizontal):** Time elapsed in the video
- **Y-axis (Vertical):** Score level
- **Line:** Connects all captured score points

The chart updates live as scores are recorded.

### Score Behavior

#### Auto-Reset Feature

The score automatically resets to 0 after a period of inactivity:

- **Reset Timeout:** Time after last adjustment before reset (default: 1000ms)
- **Reset Unit:** How much the score changes during reset (default: 1 point)
    > You can set this to `0` to disable auto-reset.
- **Reset Interval:** Time between reset increments (default: 1000ms)

**Example:** If you set score to 5 and don't touch controls, after 1 second it drops to 4, then after another second to 3, etc., until reaching 0. Same way applies to negative scores if bidirectional mode is enabled.

#### Bidirectional Scoring

If enabled in settings:

- Scores can go **negative** (e.g., -5 to +5 scale)
- Distance to zero from either side is equal, so you only need to set one range
- Useful for variables with positive and negative poles (e.g., "Emotional Valence" where negative = sad, positive = happy)

If disabled:

- Scores stay at **0 or positive** (e.g., 0 to 5 scale)
- Score won't go below 0

#### Max Score Limit

The maximum score is configurable (default: 5):

- You cannot adjust above this limit
- The score bar and chart reflect this maximum

### Audio Notifications

If "Notify Sound" is enabled:

- A sound plays when scores haven't been updated recently, notifies user to make an adjustment
- If no score change after the sound, the auto-reset will begin (if enabled)
- Volume is adjustable in Settings

### During the Experiment

**Best Practices:**

✅ **Focus on the subject** - Watch their reactions carefully
✅ **Update scores smoothly** - Small, gradual adjustments are better than sudden jumps
✅ **Stay consistent** - Apply your scoring criteria uniformly
✅ **Minimize distractions** - Keep the environment quiet
✅ **Don't overthink** - Make real-time judgments; you can review later
✅ **Let video play** - Avoid pausing unless absolutely necessary

**Don't Worry:**
- You'll have a chance to review and edit all scores after the video ends
- The system is forgiving - focus on capturing the general trend

### Experiment Completion

The experiment ends when:

- The video finishes playing, OR
- You click the **"Next"** button

You'll be taken to the Review screen if you click **"Next"**.

---

## Step 7: Review and Edit Scores

After the experiment, you enter the **Review Phase**.

### Review Screen

![Review screen with editable chart](https://80113hunterhsu.github.io/variable-tester-v2/img/pages-experiment-step-6-1.png)

**Components:**
- **Chart:** Complete visualization of all recorded scores
- **Video Player:** Video paused at the beginning
- **Data Points:** Each score entry shown as a point on the chart
- **Score Editor:** Interface to modify scores

### Editing Scores

You can change any score recorded during the experiment:

#### To Edit a Specific Score:

1. **Click on a point** in the chart
2. The video **jumps to that exact moment**
3. The video plays briefly to give context
4. Change the score by clicking the **"Edit Score"** button, and enter new score inside the popped out window, and click **"Save"**
5. The chart updates immediately after saving

#### Why Edit?

Common reasons to adjust scores:

- You noticed a delayed reaction after the fact
- A distraction occurred during recording
- You noticed an error in your original judgment

### Playback During Review

- Click anywhere on the chart to jump to that time
- Use normal playback controls to review sections
- Watch in context to verify your scores are accurate

### Finalizing

When satisfied with the data, click on **"Done"** to store the results

> **⚠️ Warning:** Once saved, you cannot edit scores later from the Results page. Make sure you're satisfied before saving.

---

## Step 8: Save and Complete

### After Saving

- The application directs you to the Result View page, which shows the detailed results of your last-conducted experiment

### Where Is the Data?

All experiment data is automatically saved to the database of the application.

Data includes: subject name, variable, timestamp, video path, all scores, settings value snapshot.

You can access this data later from the **[Results](Viewing-Results)** page.

---

## 📊 After the Experiment

### Immediate Next Steps

1. **Review the results** - Go to Results page to verify data was saved
2. **Export if needed** - Export data for analysis in other tools
3. **Conduct follow-up** - Run additional experiments if needed

### Conducting Multiple Experiments

**Tips for research with multiple trials:**

- ✅ Use consistent subject naming
- ✅ Use consistent variable names for the same type of test
- ✅ Keep settings the same across sessions (unless deliberately varied)
- ✅ Document your scoring criteria in external notes
- ✅ Export and backup data regularly

---

## 💡 Tips for High-Quality Data

### Before the Experiment

1. **Test the video** - Make sure it plays perfectly before the subject arrives
2. **Calibrate your judgment** - Watch the video once yourself to understand pacing
3. **Set up the environment** - Good lighting, quiet, comfortable seating
4. **Explain clearly** - Make sure the subject understands the process

### During the Experiment

1. **Position yourself properly** - Where you can see the subject and the controls
2. **Focus on observable behavior** - Expressions, body language, engagement cues
3. **React in real-time** - Don't try to remember and log later
4. **Stay neutral** - Don't influence the subject's reactions

### After the Experiment

1. **Review immediately** - While the session is fresh in your mind
2. **Take notes** - Document any anomalies or special circumstances
3. **Thank the subject** - Maintain good rapport for future sessions

---

## 🔄 Running Sequential Experiments

If conducting multiple experiments in one session:

1. Complete and save the first experiment
2. Return to Main Menu
3. Click "Start" again for the next experiment
4. Repeat the process

**The application is designed for this workflow** - no need to close and reopen between experiments.

---

## ⚠️ Common Issues During Experiments

### Video Playback Problems

**Issue:** Video stutters or freezes
**Solution:** Ensure no other programs are using high CPU/memory. See [Troubleshooting](Troubleshooting#video-playback-issues).

### Accidental Closures

**Issue:** Accidentally closed the application mid-experiment
**Result:** Data is NOT saved if experiment wasn't completed
**Prevention:** Be careful with window controls during active experiments

### Score Not Changing

**Issue:** Pressing controls but score doesn't change
**Check:** You may have reached max/min score limits
**Solution:** Verify your settings allow the range you need

---

## 📚 Related Topics

- **[Getting Started](Getting-Started)** - Introduction to the application
- **[Configuring Settings](Configuring-Settings)** - Customize experiment parameters
- **[Viewing Results](Viewing-Results)** - Access and analyze experiment data
- **[Troubleshooting](Troubleshooting)** - Solve common problems

---

*Last Updated: November 2025*