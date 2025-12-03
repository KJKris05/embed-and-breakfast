# Sleep Monitoring Results: Interpretation Guide

*A Complete Beginner's Guide to Understanding Your Sleep Analysis Data*

---

## Table of Contents
1. [How to Navigate the Output Folder](#1-how-to-navigate-the-output-folder)
2. [How to Interpret Each Sensor Signal](#2-how-to-interpret-each-sensor-signal)
3. [How to Interpret Each Plot Type](#3-how-to-interpret-each-plot-type)
4. [How to Read Per-User Reports](#4-how-to-read-per-user-reports)
5. [How to Read Inter-User Comparison](#5-how-to-read-inter-user-comparison)
6. [How to Interpret the Final Summary](#6-how-to-interpret-the-final-summary)
7. [How to Derive Actionable Insights](#7-how-to-derive-actionable-insights)
8. [Quick Reference & Troubleshooting](#8-quick-reference--troubleshooting)

---

## 1. How to Navigate the Output Folder

### 📁 Directory Structure Overview

```
sleep_analysis_output/
├── raw_data/                    # 📊 Original sensor readings
│   ├── user1/
│   ├── user2/
│   ├── user3/
│   └── user4/
├── reports/                     # 📄 Text summaries and analysis
│   ├── final_summary.md        # 🎯 Main findings document
│   ├── user1/
│   │   └── user_summary.md
│   ├── user2/
│   ├── user3/
│   ├── user4/
│   └── inter_user/
├── visualizations/              # 📈 All graphs and charts
│   ├── user1/
│   ├── user2/
│   ├── user3/
│   └── user4/
└── *.zip files                  # 📦 Packaged results
```

### 🗂️ What Each Folder Contains

#### **`raw_data/`** - Your Sensor Readings
- **Contains**: CSV files with timestamps and sensor values
- **File types**: `.csv` files
- **Most important**: `session_0.csv` (baseline), `session_1.csv` (first sleep night)
- **How to read**: Open with Excel, Google Sheets, or any text editor
- **Columns meaning**:
  - `created_at`: Time when measurement was taken
  - `bpm`: Heart rate (beats per minute)
  - `spo2`: Blood oxygen level (percentage)
  - `ecg`: Heart electrical activity (raw signal)
  - `emg`: Muscle activity (raw signal)
  - `mpu`: Movement/motion magnitude
  - `user`: Which person (1-4)
  - `session`: Which night (0=baseline, 1-3=sleep nights)

#### **`reports/`** - Written Analysis
- **Contains**: Markdown text files with findings
- **File types**: `.md` files (readable as plain text)
- **Most important**: `final_summary.md` (start here!)
- **Per-user reports**: `user1/user_summary.md` etc.
- **How to read**: Double-click to open, or use any text editor

#### **`visualizations/`** - All Your Graphs
- **Contains**: PNG image files showing data patterns
- **File types**: `.png` files
- **Most important**: `baseline_vs_sessions.png`, `raw_timeseries.png`
- **How to view**: Double-click to open in image viewer

---

## 2. How to Interpret Each Sensor Signal

### 💓 **BPM (Heart Rate)**
*Think of it as your body's "engine speed"*

**What it means:**
- **Normal range**: 60-100 beats per minute
- **During sleep**: Should gradually decrease (your heart "slows down")
- **High BPM**: Stress, activity, or poor sleep
- **Low BPM**: Deep relaxation, good sleep quality

**Expected Sleep Pattern:**
```
Baseline (awake):    70-80 BPM  ████████
Sleep Session 1:     65-75 BPM  ██████
Sleep Session 2:     60-70 BPM  ████
Sleep Session 3:     60-70 BPM  ████
                     (Lower = Better Sleep)
```

**Real Example Interpretation:**
- "User 1's BPM dropped from 70.4 (baseline) to 63.7 (session 3) = Good sleep progression"
- "If BPM stays high during sleep = Possible stress/poor sleep quality"

---

### 📈 **ECG (Heart Electrical Activity)**
*Like a heartbeat "fingerprint" showing rhythm quality*

**What the peaks represent:**
- Each peak = One heartbeat
- **Peak height**: How strong the heart contracts
- **Peak spacing**: How regular the rhythm is
- **Peak shape**: Heart electrical health

**Dominant Frequency Meaning:**
- **0.8-1.2 Hz**: Normal heart rhythm (~50-72 BPM)
- **Higher frequency**: Faster heart rate
- **Irregular patterns**: Possible arrhythmia (mention to doctor)

**How to Spot Abnormalities:**
```
Normal ECG:     ∩   ∩   ∩   ∩   (Regular peaks)
Irregular:      ∩  ∩    ∩ ∩     (Uneven spacing)
Arrhythmia:     ∩ ∩∩  ∩    ∩    (Cluster patterns)
```

---

### 🫁 **SpO₂ (Blood Oxygen)**
*Your body's "oxygen fuel gauge"*

**Meaning of levels:**
- **98-100%**: Excellent oxygen levels
- **95-97%**: Good, normal during sleep
- **90-94%**: Concerning, possible breathing issues
- **Below 90%**: Serious hypoxia, see a doctor

**How dips appear in graphs:**
```
Normal:    ████████████████████  (Stable high line)
With dips: ████▼██▼████▼██████  (Drops below 95%)
```

**What SpO₂ dips mean:**
- **Few dips (0-10)**: Normal sleep breathing
- **Many dips (20+)**: Possible sleep apnea or breathing problems
- **Duration matters**: Long dips (>10 seconds) more concerning than short ones

---

### 💪 **EMG (Muscle Activity)**
*Your body's "tension meter"*

**What it indicates:**
- **High EMG**: Muscle tension, restlessness, poor relaxation
- **Low EMG**: Deep muscle relaxation, good sleep quality
- **RMS value**: Average muscle tension over time

**Expected Sleep Pattern:**
```
Awake (baseline):  High EMG     ▲▲▲▲▲▲▲▲
Light sleep:       Medium EMG   ▲▲▲▲
Deep sleep:        Low EMG      ▲▲
REM sleep:         Very low EMG ▲
```

**Real Example:**
- "User EMG dropped from 162.4 (baseline) to 153.7 (sleep) = Good muscle relaxation"

---

### 🏃 **Motion/MPU (Movement)**
*Your "restlessness detector"*

**Magnitude meaning:**
- **High values**: Lots of tossing, turning, movement
- **Low values**: Still, peaceful sleep
- **Bursts**: Sudden movement episodes

**How motion spikes appear:**
```
Peaceful sleep: ___▲_____▲_____ (Few, small spikes)
Restless sleep: ▲▲▲_▲▲▲▲_▲▲▲▲ (Many large spikes)
```

**Correlation with sleep depth:**
- **Less motion** = **Deeper sleep**
- **Motion bursts during deep sleep** = Possible disturbances
- **Consistent high motion** = Poor sleep quality

---

### 🌡️ **Temperature** (if available)
*Your body's "sleep readiness indicator"*

**Normal patterns:**
- **Stable temperature**: Good sleep regulation
- **Large fluctuations**: Possible illness or poor sleep environment
- **Gradual decrease**: Natural sleep progression

---

## 3. How to Interpret Each Plot Type

### 📊 **Line Plot (Raw Signals) - `raw_timeseries.png`**

**What to look for:**
```
Good sleep pattern:
BPM:  ████▼▼▼▼____▼▼▼▼  (Gradual decrease)
SpO₂: ████████████████  (Stable high)
EMG:  ████▼▼▼▼▼▼______  (Decreasing tension)
```

**Example interpretation:**
- "If all lines trend downward from baseline to sleep sessions = Improving sleep quality"
- "If SpO₂ line has many dips = Breathing concerns"
- "If motion line stays high = Restless sleep"

### 📈 **Bar Chart (Baseline vs Sessions) - `baseline_vs_sessions.png`**

**How to compare:**
```
BPM bars:    [Baseline] [S1] [S2] [S3]
Height:         ████    ███  ██   ██
Interpretation: Getting lower = Better sleep
```

**What good progression looks like:**
- **BPM**: Decreasing bars (heart rate slowing)
- **Motion**: Decreasing bars (less restlessness)
- **EMG**: Decreasing bars (more relaxation)
- **SpO₂**: Stable high bars (consistent oxygen)

### 📦 **Box Plot - `signal_distributions.png`**

**How to read variations:**
```
Box Plot Elements:
    ┌─────┐     ← Top whisker (max)
    │  ×  │     ← Box (middle 50% of data)
    │─────│     ← Median line
    │     │
    └─────┘     ← Bottom whisker (min)
      ○ ○       ← Outliers (unusual values)
```

**What it means:**
- **Narrow box**: Consistent values (good)
- **Wide box**: Variable values (less consistent)
- **Many outliers**: Irregular patterns
- **Box position**: Higher/lower average values

### 🌊 **FFT Frequency Plot - `fft_*.png`**

**What dominant frequency reveals:**
```
ECG FFT:
- Peak at ~1 Hz = Normal heart rate (~60 BPM)
- Peak at ~1.5 Hz = Faster heart rate (~90 BPM)
- Multiple peaks = Irregular rhythm

EMG FFT:
- Low frequency peak = Slow muscle contractions
- High frequency = Fast muscle tension/tremors

MPU FFT:
- Low frequency = Slow rolling/turning
- High frequency = Quick movements/restlessness
```

### 🔗 **Correlation Heatmap - `correlation_heatmap.png`**

**How to see relationships:**
```
Color Scale:
Red (1.0):    Strong positive correlation
White (0.0):  No correlation  
Blue (-1.0):  Strong negative correlation
```

**Good correlations to look for:**
- **BPM vs Motion**: Negative (blue) = Lower heart rate with less movement
- **EMG vs Motion**: Positive (red) = More muscle tension with more movement
- **SpO₂ vs others**: Should be mostly white/blue (independent of other signals)

### 📅 **Motion Activity Timeline**

**How to detect disturbances:**
```
Time:     [10PM] [12AM] [2AM] [4AM] [6AM]
Motion:   ▲▲___▲________▲▲▲___▲___
          ↑      ↑       ↑     ↑
          Sleep  Disturbance  Morning
```

### 📍 **SpO₂ Event Markers**

**How dips are identified:**
```
SpO₂ Level: ████▼██▼████▼██████
Markers:         ●   ●     ●
                 Dip Event Detected
```

### 📈 **HRV Trend Plot - `hrv_trend.png`**

**What rising/falling HRV means:**
```
Rising HRV:   Session 0 → 1 → 2 → 3
              ∩    ∩∩   ∩∩∩  ∩∩∩∩
              Better heart rate variability

Falling HRV:  Session 0 → 1 → 2 → 3
              ∩∩∩∩  ∩∩∩  ∩∩   ∩
              Decreasing variability (stress?)
```

**Interpretation:**
- **Higher HRV**: Better autonomic nervous system function
- **Increasing HRV over sessions**: Improving sleep quality
- **Decreasing HRV**: Possible stress or fatigue

---

## 4. How to Read Per-User Reports

### 📄 **user_summary.md** - Your Personal Sleep Report

**Structure walkthrough:**

#### **Summary Statistics Section**
```markdown
Total Sessions Analyzed: 4
Total Data Points: 1908
```
**What this means**: How much data was collected and analyzed

#### **Session Analysis Section**
```markdown
### Baseline
- Mean BPM: 70.4
- Mean SpO₂: 97.4%
- HRV (RMSSD): 41.1

### Sleep Session 1
- Mean BPM: 65.6
- Mean SpO₂: 96.8%
- HRV (RMSSD): 50.8
```

**Which metrics matter most:**
1. **BPM trend**: Should decrease from baseline → sessions
2. **SpO₂ stability**: Should stay above 95%
3. **HRV changes**: Higher usually means better recovery
4. **Motion totals**: Lower means more peaceful sleep

**How to evaluate improvement:**
- Compare Session 3 vs Baseline
- Look for: ↓BPM, ↑HRV, ↓Motion, stable SpO₂

**Example good progression:**
```
Baseline BPM: 70.4 → Session 3 BPM: 63.7 = ✅ Good improvement
Baseline Motion: 2553 → Session 3 Motion: 3700 = ❌ More restless
```

#### **Frequency Analysis Summary**
```markdown
### ECG - Sleep Session 1
Dominant Frequency: 0.9874 Hz
Interpretation: Normal heart rhythm during sleep
```

**What to look for:**
- **ECG frequency ~1 Hz**: Normal heart rate
- **EMG low frequency**: Good muscle relaxation
- **MPU low frequency**: Minimal movement

### 🎯 **How to Interpret All Metrics Together**

**Ideal sleep pattern combination:**
- ✅ BPM: Decreasing across sessions
- ✅ SpO₂: Stable, few dips
- ✅ HRV: Increasing or stable high
- ✅ EMG: Decreasing (more relaxed)
- ✅ Motion: Decreasing or stable low

**Warning signs to watch for:**
- ❌ BPM: Staying high or increasing
- ❌ SpO₂: Many dips or low levels
- ❌ HRV: Consistently decreasing
- ❌ Motion: Consistently high across sessions

### 📊 **Reading the Plots in /user_#/**

1. **Start with**: `baseline_vs_sessions.png`
   - Quick overview of improvement/decline
2. **Then check**: `raw_timeseries.png`
   - See actual signal patterns
3. **Finally review**: `correlation_heatmap.png`
   - Understand how your metrics relate

---

## 5. How to Read Inter-User Comparison

### 📊 **Comparison Bar Charts**

**What each chart shows:**
```
Multi-user BPM comparison:
User 1: ████████ (72 BPM average)
User 2: ██████   (65 BPM average)  ← Deepest sleeper
User 3: ███████  (70 BPM average)
User 4: ████████ (74 BPM average)
```

### 🏆 **How to Identify Key Patterns**

#### **Deepest Sleeper Identification:**
Look for the user with:
- ✅ Lowest average BPM during sleep
- ✅ Highest HRV increase
- ✅ Lowest motion totals
- ✅ Most stable SpO₂

#### **Best Oxygen Stability:**
- ✅ Fewest SpO₂ dips
- ✅ Highest minimum SpO₂ levels
- ✅ Most consistent oxygen readings

#### **FFT Differences Across Users:**
```
User 1 ECG: 1.0 Hz (normal)
User 2 ECG: 0.8 Hz (slower, deeper sleep)
User 3 ECG: 1.2 Hz (faster, lighter sleep)
```

**Interpretation example:**
> *"User 2 shows the highest HRV increase (baseline 35 → sleep 52) and lowest average motion (1200), indicating the deepest sleep quality compared to others. User 4 had the most SpO₂ dips (avg 45 per session) suggesting possible breathing interruptions."*

### 📈 **Multi-User Sleep Score Interpretation**

When comparing users, rank them by:
1. **Sleep Depth**: Lower BPM + Higher HRV = Deeper sleep
2. **Sleep Quality**: Less motion + Fewer disturbances = Better quality  
3. **Breathing Health**: Fewer SpO₂ dips + Stable oxygen = Healthier breathing

---

## 6. How to Interpret the Final Summary

### 📋 **final_summary.md Structure**

#### **Dataset Overview**
```markdown
- Total Users Analyzed: 4
- Total Sessions: 16
- Data Points Collected: 8000+ (estimated)
```
**What this tells you**: Scale and reliability of your study

#### **Per-User Highlights**
**How individual findings combine:**
- Look for consistent patterns across users
- Identify outliers (users with very different patterns)
- Note which metrics are most reliable

#### **Inter-User Comparison Section**
```markdown
- Deepest Sleeper: User 2
- Most Restless: User 4
- Best Oxygen Stability: User 1
- Most Improvement: User 3
```

**What conclusions are strong vs weak:**

**Strong conclusions** (reliable):
- Patterns seen across multiple users
- Large differences between baseline and sleep sessions
- Consistent trends across multiple metrics

**Weak conclusions** (less reliable):
- Based on single-user data only
- Small differences that could be measurement noise
- Contradictory patterns across different metrics

#### **FFT Analysis Summary**
```markdown
### ECG Dominant Frequencies
Average: 0.95 Hz
Range: 0.8-1.2 Hz
Interpretation: All users showed normal heart rhythms
```

**What dominant frequencies indicate:**
- **Consistent frequencies**: Reliable measurement system
- **Wide frequency ranges**: Variable sleep depths or measurement issues
- **Abnormal frequencies**: Possible health concerns or sensor problems

### 📊 **Using the Summary in Project Reports**

**Key points to highlight:**
1. **Sample size**: "Analyzed 4 users over 16 sleep sessions with 8000+ data points"
2. **Main findings**: "Users showed 15% average BPM reduction during sleep"
3. **Reliability**: "Consistent patterns across multiple physiological signals"
4. **Limitations**: "Results limited to X-day study period"

---

## 7. How to Derive Actionable Insights

### 🎯 **Identifying Sleep Improvement**

**Positive trend indicators:**
```
Week 1 → Week 2 → Week 3
BPM:     75   →   70   →   65  ✅ Improving
HRV:     30   →   35   →   42  ✅ Improving
Motion:  3000 → 2500 → 2000  ✅ Improving
```

**Questions to ask your data:**
1. Are sleep metrics improving over time?
2. Which user improved the most?
3. Are there consistent patterns across all users?
4. What environmental factors might explain differences?

### 🚨 **Detecting Disturbances**

**Motion-based disturbances:**
```
Timeline:  [Sleep Start] ──────[Disturbance]──────[Sleep End]
Motion:    _______________▲▲▲▲▲▲________________
Time:      11 PM          2 AM               6 AM
```

**SpO₂-based breathing issues:**
```
Normal night:     ████████████████████ (stable)
Problematic:      ████▼▼▼████▼▼▼████▼ (multiple dips)
```

### ⚠️ **Detecting Suspicious Data**

#### **ECG Artifacts:**
- Sudden extreme peaks or valleys
- Completely flat signals
- Frequencies outside 0.5-2.0 Hz range

#### **Motion Noise:**
- Constant maximum values (sensor stuck)
- Perfectly zero values for long periods
- Unrealistic spike patterns

#### **Sensor Errors:**
- SpO₂ readings of exactly 100% for hours
- BPM values below 40 or above 150 consistently
- Missing data gaps longer than 5 minutes

### 📋 **Forming Conclusions for Presentations**

#### **Strong Conclusion Template:**
> *"Analysis of X users over Y nights showed Z% improvement in [metric]. This pattern was consistent across [number] different physiological measures, suggesting [interpretation]. The findings are supported by [specific evidence]."*

#### **Example strong conclusion:**
> *"Analysis of 4 users over 3 sleep sessions showed 12% average BPM reduction from baseline to final session. This pattern was consistent across heart rate, HRV, and motion metrics, suggesting progressive sleep quality improvement. The findings are supported by FFT analysis showing increased low-frequency heart rhythm dominance."*

#### **Weak conclusion indicators to avoid:**
- "User 1 might have..." (uncertain language)
- Based on single metric only
- Contradicted by other measurements
- Very small sample sizes

---

## 8. Quick Reference & Troubleshooting

### 🎯 **Quick Metric Reference**

| Metric | Good Sleep | Poor Sleep | Units |
|--------|------------|------------|-------|
| BPM | Decreasing trend | Stays high/increases | beats/min |
| HRV | Stable or increasing | Decreasing | ms |
| SpO₂ | >95%, stable | <95%, many dips | % |
| Motion | Low, decreasing | High, increasing | magnitude |
| EMG | Decreasing | High, variable | RMS |

### 🔍 **File Priority Guide**

**Start with these files (in order):**
1. `final_summary.md` - Overview of all findings
2. `user1/user_summary.md` - Detailed individual analysis
3. `baseline_vs_sessions.png` - Quick visual comparison
4. `raw_timeseries.png` - Detailed signal patterns

### 🛠️ **Common Issues & Solutions**

#### **"My graphs look noisy/erratic"**
- **Check**: Are there sensor disconnection periods?
- **Look for**: Flat lines or extreme spikes
- **Solution**: Focus on stable data periods for analysis

#### **"Different users show opposite patterns"**
- **Normal**: People have different sleep patterns
- **Check**: Are measurement conditions consistent?
- **Focus on**: Individual improvement rather than absolute comparisons

#### **"Some metrics don't make sense"**
- **Check**: FFT analysis for sensor artifacts
- **Look at**: Multiple metrics together for consistency
- **Remember**: No single metric tells the whole story

### 📚 **Analogies for Easy Understanding**

- **BPM**: Like a car's RPM - lower during "idle" (sleep)
- **HRV**: Like calmness meter - higher variability = more relaxed
- **SpO₂**: Like fuel gauge - should stay full (>95%)
- **EMG**: Like tension meter - lower = more relaxed
- **Motion**: Like restlessness detector - lower = more peaceful
- **FFT**: Like finding the main rhythm in a song

### ⚕️ **Important Medical Disclaimer**

**This system is for educational and research purposes only.**
- Results are not medical diagnoses
- Consult healthcare professionals for sleep concerns
- Use data for academic projects and learning
- Do not make health decisions based solely on these metrics

---

## 📖 **Conclusion**

This guide provides a framework for interpreting sleep monitoring data from multiple physiological sensors. Remember that sleep is complex and individual - focus on patterns and trends rather than absolute numbers. Use this analysis as a starting point for deeper investigation into sleep physiology and biomedical signal processing.

**For academic use**: This data provides excellent examples of time-series analysis, signal processing, and multi-modal physiological monitoring.

**For personal insight**: Focus on long-term trends and consistent patterns across multiple metrics.

**For further study**: Consider correlating these findings with subjective sleep quality reports and environmental factors.

---

*Generated for Sleep Quality Monitoring System Analysis*  
*Last updated: December 2025*