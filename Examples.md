# Examples

This page provides practical examples and sample data to help you get started with Variable Tester v2.

## 📚 Sample Experiments

### Example 1: Measuring Student Attention

**Scenario:** Educational researcher testing attention levels during a 10-minute lecture video.

**Setup:**
- Subject: "Student_A"
- Variable: "Attention_Level"
- Video: Educational lecture (MP4, 10 minutes)
- Settings: Default (bidirectional off, max score 5)

**Scoring Criteria:**
- 0: Eyes closed, distracted
- 1: Minimal focus, fidgeting
- 2: Occasional glances away
- 3: Mostly attentive, some notes
- 4: Fully engaged, active note-taking
- 5: Intense focus, asking questions

**Expected Results:** Scores fluctuate between 2-4, with dips during complex topics.

### Example 2: Emotional Response to Advertising

**Scenario:** Marketing study measuring emotional response to a 2-minute commercial.

**Setup:**
- Subject: "Viewer_01"
- Variable: "Emotional_Valence"
- Video: Product advertisement (MP4, 2 minutes)
- Settings: Bidirectional on, max score 5

**Scoring Criteria:**
- -5: Extremely negative (disgust, anger)
- -3: Somewhat negative (dislike, boredom)
- 0: Neutral
- +3: Somewhat positive (interest, amusement)
- +5: Extremely positive (excitement, joy)

**Expected Results:** Negative scores during problem presentation, positive during solution reveal.

### Example 3: Anxiety Levels in Therapy Sessions

**Scenario:** Psychologist tracking anxiety during exposure therapy video.

**Setup:**
- Subject: "Patient_X"
- Variable: "Anxiety_Level"
- Video: Therapy exposure content (MP4, 5 minutes)
- Settings: Bidirectional off, max score 10, reset unit 0.5

**Scoring Criteria:**
- 0: Completely calm, relaxed
- 2: Mild discomfort
- 4: Moderate anxiety
- 6: High anxiety, visible tension
- 8: Severe anxiety, avoidance behaviors
- 10: Panic-level distress

**Expected Results:** Gradual increase with occasional spikes.

## 📊 Sample Data

### CSV Export Format

```
time(s),time(m/s),score
11,0'11",5
12,0'12",5
13,0'13",5
14,0'14",5
15,0'15",5
16,0'16",4
17,0'17",3
18,0'18",2
19,0'19",1
20,0'20",0
```

## 🎯 Best Practices Examples

### Consistent Naming Convention

**Good Examples:**
- Subject: "Subject_001", "John_Doe_Session1"
- Variable: "Interest_Level", "Anxiety_Score", "Engagement_Rating"

**Avoid:**
- Random names: "Test1", "Person"
- Inconsistent: "Interest" vs "Attention" for same variable

### Settings for Different Scenarios

| Scenario              | Bidirectional | Max Score | Update Interval | Reset Unit |
| --------------------- | ------------- | --------- | --------------- | ---------- |
| Simple rating (1-5)   | Off           | 5         | 1000ms          | 1          |
| Emotional valence     | On            | 5         | 500ms           | 0.5        |
| Fine-grained analysis | Off           | 10        | 200ms           | 0.1        |
| Long observation      | Off           | 5         | 2000ms          | 0          |

### Video Preparation Tips

1. **Test Playback:** Always preview videos before experiments
2. **Consistent Format:** Convert all videos to H.264 MP4
3. **Appropriate Length:** 2-15 minutes for most studies
4. **Clear Audio:** Ensure audio is audible if relevant

## 📈 Analyzing Sample Results

### Chart Interpretation

- **Steady line:** Consistent variable level
- **Sharp changes:** Sudden shifts in response
- **Gradual slopes:** Building or fading reactions
- **Oscillations:** Variable fluctuations

### Statistical Analysis

Use exported data in tools like:
- Excel/Google Sheets for basic stats
- R/Python for advanced analysis
- SPSS for psychological research

---

*Last Updated: November 2025*
