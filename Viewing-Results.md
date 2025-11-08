# Viewing Results

The Results page allows you to access, review, and export data from all your completed experiments. This guide explains how to navigate and use the Results features.

## 📊 Accessing Results

### From the Main Menu

1. Launch Variable Tester v2
2. Click **"Results"** button in the home page or on the Navbar menu

![Page: Home](https://80113hunterhsu.github.io/variable-tester-v2/img/pages-home.png)

---

## 📋 Results List View

When you open the Results page, you'll see a **table or list** of all experiments.

![Results list](https://80113hunterhsu.github.io/variable-tester-v2/img/pages-results.png)

### Information Displayed

Each row in the list shows:

| Column           | Description                                 |
| ---------------- | ------------------------------------------- |
| **Datetime**     | When the experiment was conducted           |
| **Subject Name** | The name entered for the experiment subject |
| **Variable**     | What was being measured                     |

---

## 🔍 Viewing Experiment Details

### Opening an Experiment

To view detailed results:

1. **Click on any row** in the results list
2. The detailed view will open, which is the Result View page, the same page you see after completing an experiment

### Detailed View Screen

The detailed view shows comprehensive information about the selected experiment.

![Detailed result view - 1](https://80113hunterhsu.github.io/variable-tester-v2/img/pages-result-view-1.png)

**Components:**

#### 1. Experiment Metadata

- **Subject Name:** Who participated
- **Variable Name:** What was measured
- **Date and Time:** When the experiment was conducted
- **Video File:** File name of the video used

#### 2. Interactive Chart

An interactive line chart showing all score data points over time. Same as the chart you see in Experiment Steps 5 and 6.

**Chart Features:**
- **X-axis:** Time (in seconds or minutes)
- **Y-axis:** Score values
- **Line:** Connects all recorded scores
- **Data Points:** Individual score captures (may be visible or hidden depending on density)
- **Hover/Click:** Get exact values at specific times (if supported)

**Chart Controls:**
- **Zoom:** Drag each side of the range selector at the bottom to zoom in for fine details
- **Pan:** Drag the range selector horizontally to view different time segments

**Reading the Chart:**
The chart visualizes how the measured variable changed throughout the experiment.

*Example Interpretation (for "Interest Level" on 0-5 scale):*
- **Flat lines** = Consistent interest level
- **Upward slopes** = Increasing interest  
- **Downward slopes** = Decreasing interest
- **Sharp changes** = Sudden shifts in the variable
- **Oscillations** = Variable fluctuating

![Detailed result view - 2](https://80113hunterhsu.github.io/variable-tester-v2/img/pages-result-view-2.png)

#### 3. Settings Used

A list of the settings that were active during this experiment - important for comparing experiments or replicating conditions.

![Detailed result view - 3](https://80113hunterhsu.github.io/variable-tester-v2/img/pages-result-view-3.png)

---

## 🔍 Search & Filter Experiments

Use the search box in the results list to filter experiments by:

- **Subject Name:** Find experiments for specific subjects
- **Variable:** Compare all experiments testing the same variable  
- **Date/Time:** Locate experiments from specific time periods

---

## 📥 Exporting Data

Export experiment data for analysis in other software using the **"Export"** button in the detailed view.

**Available Formats:**

| Format               | Best For                                   | Contains                                               |
| -------------------- | ------------------------------------------ | ------------------------------------------------------ |
| **CSV**              | Excel, Google Sheets, statistical software | Time stamps (seconds & mm'ss" format) and score values |
| **Images (PNG/JPG)** | Reports, presentations                     | Static chart image                                     |

**Export Steps:**
1. Open the detailed view for the experiment
2. Click **"Export"** or **"Download"** button  
3. Choose format (CSV or JSON)
4. Select save location and click **"Save"**

---

## 🗑️ Deleting Experiments

**To Delete:**
1. Open the detailed view of the experiment
2. Click the **"Delete"** button (red outline) in the experiment information section
3. Confirm deletion when prompted

> **⚠️ Warning:** Deletion is permanent and cannot be undone. Export data first if needed.

**Common Reasons to Delete:**
- Test experiments and practice runs
- Invalid data from failed experiments  
- Duplicate entries
- Privacy after analysis completion

---

## 🛠️ Troubleshooting Results

### Missing Experiments

**Issue:** Expected experiments don't appear in the list

**Possible Causes:**
- Experiment wasn't saved (application closed before saving)
- Database corruption (unlikely to happen)

**Solutions:**
- Always ensure experiments are properly saved before exiting
- See [Troubleshooting](Troubleshooting#missing-data)

### Chart Not Displaying

**Issue:** Chart area is blank or shows error

**Possible Causes:**
- Corrupt experiment data
- Application issue

**Solutions:**
- Restart the application
- Try exporting data to verify it exists
- Report bug if persistent

---

## 📚 Related Topics

- **[Conducting an Experiment](Conducting-an-Experiment)** - Run experiments and collect data
- **[Configuring Settings](Configuring-Settings)** - Adjust data collection parameters
- **[Troubleshooting](Troubleshooting)** - Fix data viewing issues

---

*Last Updated: November 2025*