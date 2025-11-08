# Getting Started

Welcome to Variable Tester v2! This guide will walk you through the basics of using the application. By the end, you'll understand the main features and be ready to conduct your first experiment.

## 📖 What is Variable Tester v2?

Variable Tester v2 is an application designed to help you conduct experiments where you measure how a **variable** (something you're testing) changes over time while a subject watches a video.

**Common Use Cases:**
- Measuring responses and alterations to video content
- Tracking variable levels during experiments

---

## 🎯 Understanding the Interface

When you launch Variable Tester v2, you'll see the **Main Menu** with three main sections:

![Page: Home](https://80113hunterhsu.github.io/variable-tester-v2/img/pages-home.png)

### Main Menu Options

| Section          | Purpose                              | When to Use                                           |
| ---------------- | ------------------------------------ | ----------------------------------------------------- |
| 🧪 **Experiment** | Start a new experiment session       | Ready to conduct an experiment with a subject         |
| 📊 **Results**    | View past experiment data and charts | Review, analyze, or export previous experiments       |
| ⚙️ **Settings**   | Customize how experiments work       | Before your first experiment, or to adjust parameters |

---

## 🚀 Your First Experiment (Quick Tutorial)

Let's run a simple test experiment to familiarize yourself with the workflow.

### Prerequisites

Before starting, make sure you have:
- ✅ A video file in **MP4 format** on your computer
- ✅ A few minutes of time
- ✅ A test "subject name" and "variable name" (you can use "Test Subject" and "Attention" for practice)

---

### Step-by-Step: Run a Test Experiment

#### Start the Experiment

1. From the Main Menu, click **"Start"** under the Experiment section
2. You'll be taken to the experiment setup screen

![Experiment start screen](https://80113hunterhsu.github.io/variable-tester-v2/img/pages-experiment.png)

#### Step 1: Enter Subject Information

You'll be asked to provide:

- **Subject Name:** The person being tested (e.g., "John Doe" or "Subject 001")
- **Variable Name:** What you're measuring (e.g., "Happiness", "Interest", "Attention")

**For this tutorial, enter:**
- Subject Name: `Test Subject`
- Variable Name: `Attention`

Click **"Next"** to continue.

![Subject information entry screen](https://80113hunterhsu.github.io/variable-tester-v2/img/pages-experiment-step-1.png)

#### Step 2: Read the Instructions

The application will display instructions for the subject. This screen explains:
- How to watch the video
- How the experimenter will record scores
- What to expect during the session

Click **"Next"** when ready.

![Instructions screen](https://80113hunterhsu.github.io/variable-tester-v2/img/pages-experiment-step-2.png)

#### Step 3: Select Your Video

1. Click on the **"Choose Video"** section, or drag and drop your MP4 file into the area
2. Click **"Next"** to preview

![Video selection dialog](https://80113hunterhsu.github.io/variable-tester-v2/img/pages-experiment-step-3.png)

#### Step 4: Preview the Video

- The selected video will play in preview mode
- Verify it's the correct video
- If wrong, click **"Back"** to select a different file
- If correct, click **"Next"**

![Video preview screen](https://80113hunterhsu.github.io/variable-tester-v2/img/pages-experiment-step-4.png)

#### Step 5: Conduct the Experiment

This is the main experiment screen. Here's what you'll see:

**Left Side:** The video playing
**Right Side:** A real-time chart showing scores

![Active experiment screen with video and chart](https://80113hunterhsu.github.io/variable-tester-v2/img/pages-experiment-step-5.png)

**How to Record Scores:**

- Use the **score buttons** or **keyboard shortcuts** to adjust the score
- The score represents the current level of the variable you're measuring
- A horizontal button array (Score Buttons) shows the current score, one of these buttons is highlighted to indicate the current score
- Scores are automatically captured at regular intervals
    > The interval can be configured in Settings

**Score Controls:**
- **Increase:** Click the `+` button or press the **Up Arrow** key
- **Decrease:** Click the `-` button or press the **Down Arrow** key
- **Set to specific:** Use the Score Buttons to set a specific score

**Auto Reset:**
- After inactivity, the score automatically resets to 0
- This helps avoid bias from forgotten scores
- The reset timeout can be configured in Settings

**Tips for Your First Test:**
- Try changing the score a few times while the video plays
- Watch how the chart updates in real-time
- Notice the score buttons at the bottom showing your current score

Let the video play until it ends, then click on **Next** to proceed.

#### Step 6: Review and Edit Scores

After the video ends, you'll see the **Review Screen**:

- The complete chart of all recorded scores
- The video is paused at the beginning

**You can edit scores:**
1. Click on any point in the chart
2. The video jumps to that exact moment and plays briefly
3. Click **"Edit Score"** to change the score at the specific time
4. Move to another point or click **"Save"**

![Review screen with editable chart](https://80113hunterhsu.github.io/variable-tester-v2/img/pages-experiment-step-6-1.png)
![Review screen with editable chart](https://80113hunterhsu.github.io/variable-tester-v2/img/pages-experiment-step-6-2.png)

When satisfied with the data, click **"Done"** to save the experiment. You'll be directed to the Result View page.

---

## 📊 Viewing Your Test Experiment

After completing your test experiment:

1. From the navbar menu, click **"Results"**
2. Find your "Test Subject - Attention" experiment
3. Click on that row to view details

![Results list with the test experiment highlighted](https://80113hunterhsu.github.io/variable-tester-v2/img/pages-results.png)

**What You'll See:**
- Subject name, variable tested, date/time
- Video file name used for the experiment
- Complete interactive chart with zoom/pan controls
- Export options (CSV, images)
- Settings snapshot used during experiment

![Detailed result view - 1](https://80113hunterhsu.github.io/variable-tester-v2/img/pages-result-view-1.png)
![Detailed result view - 2](https://80113hunterhsu.github.io/variable-tester-v2/img/pages-result-view-2.png)
![Detailed result view - 3](https://80113hunterhsu.github.io/variable-tester-v2/img/pages-result-view-3.png)

---

## ⚙️ Understanding Settings (Optional)

Before conducting real experiments, you may want to customize settings:

1. From the Main Menu, click **"Settings"**
2. Adjust parameters like score range, update intervals, and reset behavior

![Settings page](https://80113hunterhsu.github.io/variable-tester-v2/img/pages-settings.png)

Settings are automatically saved and persist across sessions.

---

## 🎓 Key Concepts to Remember

### 1. **Subject**
The person participating in the experiment. Each experiment is linked to one subject.

### 2. **Variable**
What you're measuring during the experiment (e.g., "Anxiety").

### 3. **Score**
The numerical value representing the current level of the variable. This changes throughout the experiment.

### 4. **Update Interval**
How frequently the application saves your current score (default: every 1 second).

### 5. **Chart**
The visual representation of how scores changed over time during the video.

---

## 📝 Best Practices

Now that you know the basics, here are some tips for successful experiments:

✅ **Prepare Your Videos First** - Have them ready and tested
✅ **Configure Settings Before Starting** - Less disruption during experiments
✅ **Use Clear Variable Names** - "Happiness Level" is better than "Test1"
✅ **Review Scores After Each Experiment** - Catch any errors immediately
✅ **Keep Consistent Scoring** - Define what each score level means beforehand
✅ **Export Data Regularly** - Back up your results

---

## ⏭️ What's Next?

Now that you understand the basics:

1. **[Conducting an Experiment](Conducting-an-Experiment)** - Detailed guide for real experiments
2. **[Configuring Settings](Configuring-Settings)** - Customize all parameters
3. **[Viewing Results](Viewing-Results)** - Learn about data analysis and export
4. **[Troubleshooting](Troubleshooting)** - Solutions to common problems

---

## 🆘 Need Help?

If something isn't clear:

- **[Read the FAQ](FAQ)** for quick answers
- **[Check Troubleshooting](Troubleshooting)** for common issues
- **[Report a Problem](https://github.com/80113hunterhsu/variable-tester-v2/issues/new)** if you found a bug

---

*Last Updated: November 2025*