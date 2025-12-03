# Collected Data and Analysis

📊 **Complete dataset** from 4 users across 16 monitoring sessions

## 📁 Directory Structure

```
Collected_Data_And_Analysis/
├── raw_data/           # CSV files: 4 users × 4 sessions each
├── reports/            # Analysis summaries + final_summary.md
└── visualizations/     # 68 plots: timeseries, FFT, correlations
```

---

## 📋 **Raw Data** (`raw_data/`)

**Structure**: `user_1/` to `user_4/`, each with:
- `session_0.csv` - Baseline (awake)
- `session_1-3.csv` - Sleep sessions

**Data Columns**: timestamp, bpm, spo2, ecg, emg, mpu, user, session  
**Quality**: >95% capture rate, 15-second sampling, 1,600+ points total

---

## 📊 **Reports** (`reports/`)

**📋 `final_summary.md`** - Master analysis:
- **Key Findings**: -15.7% heart rate, -29.4% motion, 482 SpO₂ events
- **Signal Processing**: FFT analysis, event detection (915 movement episodes)
- **Cross-user**: User 3 = deepest sleeper, User 4 = most restless

**👤 `user[1-4]/user_summary.md`** - Individual analysis per user

---

## 📈 **Visualizations** (`visualizations/`)

**Per-user plots** in `user1/` to `user4/` (17 plots each):

**Core Analysis**:
- `raw_timeseries.png` - Complete physiological timeline
- `baseline_vs_sessions.png` - Statistical comparisons
- `correlation_heatmap.png` - Parameter relationships  
- `hrv_trend.png` - Heart rate variability progression

**FFT Analysis** (12 plots per user):
- `fft_ecg_user[X]_session[0-3].png` - ECG frequency analysis
- `fft_emg_user[X]_session[0-3].png` - EMG frequency analysis  
- `fft_mpu_user[X]_session[0-3].png` - Motion frequency analysis

---

**Status**: ✅ **Complete Dataset** | **Updated**: Dec 2, 2025
- **Consistency**: Uniform 15-second sampling intervals
- **Validity**: Physiologically reasonable value ranges maintained
- **Missing Data**: <5% interpolated using forward-fill method

---

## 📊 Reports (`reports/`)

### Individual User Reports (`user1/`, `user2/`, `user3/`, `user4/`)

Each user directory contains:
- **`user_summary.md`** - Comprehensive individual analysis including:
  - Session-by-session physiological changes
  - Baseline vs sleep session comparisons
  - FFT frequency analysis for ECG, EMG, and motion
  - Event detection results (movement, SpO₂ dips, low HRV)
  - Sleep quality scoring and recommendations

### Inter-User Analysis (`inter_user/`)
*Directory prepared for comparative analysis between users*

### Global Summary (`final_summary.md`)
**Master analysis document** containing:

#### Dataset Overview
- 4 users analyzed across 16 total sessions
- 1,600+ data points collected and processed
- Complete physiological monitoring dataset

#### Key Physiological Findings
- **Heart Rate Changes**: -8.3% to -16.4% decrease from baseline
- **HRV Variability**: Range from -89.5% to +12.4% change
- **Motion Reduction**: -25.6% to -51.1% decrease during sleep
- **Oxygen Stability**: Consistent 96.9-97.0% SpO₂ levels

#### Signal Processing Results
- **ECG Frequency Analysis**: Average 0.0035 Hz dominant frequency
- **EMG Activity Patterns**: Average 0.0014 Hz during sleep
- **Motion Frequency**: Average 0.0056 Hz movement patterns

#### Event Detection Summary
- **915 Total Movement Episodes** detected across all users
- **482 SpO₂ Dip Events** identified and categorized
- **222 Low HRV Periods** recorded during monitoring

#### Sleep Quality Insights
- **Deepest Sleeper**: User 3 (lowest motion, stable vitals)
- **Most Restless**: User 4 (highest motion variability)
- **Best Oxygen Stability**: User 3 (minimal SpO₂ fluctuations)
- **Greatest Improvement**: User 4 (baseline to session 3 progression)

---

## 📈 Visualizations (`visualizations/`)

### Per-User Visualization Sets

Each user directory (`user1/`, `user2/`, `user3/`, `user4/`) contains identical plot sets:

#### Time Series Analysis
- **`raw_timeseries.png`** - Complete physiological data timeline
  - Multi-panel plot showing BPM, SpO₂, ECG, EMG, and motion over time
  - Session boundaries clearly marked
  - Trend lines for each physiological parameter

#### Statistical Analysis  
- **`baseline_vs_sessions.png`** - Comparative analysis plot
  - Box plots comparing baseline vs sleep session values
  - Statistical significance indicators
  - Percentage change calculations displayed

- **`signal_distributions.png`** - Probability distribution analysis
  - Histograms for each physiological parameter
  - Normal distribution overlays
  - Statistical moments (mean, std, skewness) annotated

#### Correlation Analysis
- **`correlation_heatmap.png`** - Physiological parameter correlations
  - Pearson correlation coefficients between all parameters
  - Color-coded correlation strength indicators
  - Significance levels marked

#### Trend Analysis
- **`hrv_trend.png`** - Heart Rate Variability progression
  - Session-by-session HRV changes
  - Moving average trend lines
  - Autonomic nervous system state indicators

#### Frequency Domain Analysis (FFT)
**ECG Frequency Analysis**:
- `fft_ecg_user[X]_session0.png` - Baseline ECG spectrum
- `fft_ecg_user[X]_session1.png` - Sleep session 1 ECG spectrum  
- `fft_ecg_user[X]_session2.png` - Sleep session 2 ECG spectrum
- `fft_ecg_user[X]_session3.png` - Sleep session 3 ECG spectrum

**EMG Frequency Analysis**:
- `fft_emg_user[X]_session0.png` - Baseline EMG spectrum
- `fft_emg_user[X]_session1.png` - Sleep session 1 EMG spectrum
- `fft_emg_user[X]_session2.png` - Sleep session 2 EMG spectrum  
- `fft_emg_user[X]_session3.png` - Sleep session 3 EMG spectrum

**Motion Frequency Analysis**:
- `fft_mpu_user[X]_session0.png` - Baseline motion spectrum
- `fft_mpu_user[X]_session1.png` - Sleep session 1 motion spectrum
- `fft_mpu_user[X]_session2.png` - Sleep session 2 motion spectrum
- `fft_mpu_user[X]_session3.png` - Sleep session 3 motion spectrum

#### FFT Plot Features
- **Frequency Range**: 0-0.5 Hz (relevant physiological frequencies)
- **Power Spectral Density**: Logarithmic scale for better visualization
- **Dominant Frequency**: Clearly marked peak frequencies
- **Session Comparison**: Consistent scales for comparative analysis

---

## 🔍 Analysis Methodology

### Data Preprocessing
1. **Data Cleaning**: Remove outliers using IQR method
2. **Smoothing**: Moving average filtering for noise reduction
3. **Normalization**: Z-score standardization for comparison
4. **Interpolation**: Forward-fill method for missing values

### Feature Extraction
1. **HRV Calculation**: Manual RMSSD calculation from BPM data
2. **Motion Metrics**: Total movement and variability quantification
3. **Event Detection**: Threshold-based detection for anomalies
4. **Frequency Analysis**: FFT computation for spectral characteristics

### Statistical Analysis
1. **Descriptive Statistics**: Mean, median, standard deviation
2. **Comparative Analysis**: Baseline vs sleep session comparisons  
3. **Correlation Analysis**: Pearson correlation between parameters
4. **Trend Analysis**: Session progression and improvement tracking

### Visualization Standards
- **Consistent Color Schemes**: Blue for baseline, green/orange/red for sleep sessions
- **Statistical Annotations**: Mean values and percentage changes displayed
- **Professional Formatting**: Publication-ready plots with proper labels
- **Multi-panel Layouts**: Efficient use of space for comprehensive views

---

## 💾 Data Usage Notes

### For Researchers
- All data is anonymized with user identifiers only
- Raw sensor values available for custom analysis
- Preprocessing pipeline documented in analysis code
- Statistical summaries provided for quick reference

### For Students  
- Complete dataset suitable for signal processing exercises
- Visualization examples demonstrate best practices
- Analysis pipeline serves as template for similar projects
- Results interpretation guides provided

### For Technical Review
- Data quality metrics documented
- Analysis methodology fully described  
- Reproducible results with provided code
- Version control maintains data integrity

---

## 📋 Data Access

**File Format**: CSV (comma-separated values)  
**Encoding**: UTF-8  
**Compression**: None (raw data)  
**Size**: ~2.5 MB total dataset  

**Analysis Code**: Available in `/Code/Data_Analysis/sleep_analysis_main.py`  
**Generated**: December 2, 2025  
**Last Updated**: December 2, 2025  

---

*This dataset represents a complete physiological monitoring study suitable for academic research, student projects, and technical analysis in the field of sleep monitoring and embedded systems.*