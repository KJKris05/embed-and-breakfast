# Data and Analysis - Demo Version

🎬 **Demo-ready analysis results** from Sleep Quality Monitoring System

## 📁 Directory Structure

```
Data_And_Analysis/
└── sleep_analysis_output/
    ├── raw_data/           # 4 users × 4 sessions = 16 CSV files
    ├── reports/            # final_summary.md + individual user reports
    └── visualizations/     # 68 professional plots ready for presentation
```

---

## 🎯 **Demo Highlights**

**📊 Dataset**: 1,600+ data points, >95% capture rate, 15-second sampling  
**🔬 Analysis**: FFT processing, event detection, statistical correlation  
**📈 Key Results**: -15.7% heart rate, -29.4% motion, 482 SpO₂ events, 915 movement episodes

---

## 🚀 **Quick Demo Access**

**📋 Start Here**: `sleep_analysis_output/reports/final_summary.md`  
**👤 User Examples**: `reports/user[1-4]/user_summary.md`  
**📈 Visual Impact**: `visualizations/user1/raw_timeseries.png`  
**🔬 Technical Depth**: `visualizations/user1/fft_ecg_user1_session1.png`

---

**Demo Ready**: ✅ **Complete** | **Updated**: Dec 2, 2025

---

## 🗂️ File Organization

### `sleep_analysis_output/raw_data/`

**User Folders**: `user_1/`, `user_2/`, `user_3/`, `user_4/`

Each contains:
```
session_0.csv    # Baseline (awake state)
session_1.csv    # Sleep session 1  
session_2.csv    # Sleep session 2
session_3.csv    # Sleep session 3
```

**Data Columns**:
- `timestamp` - Collection time
- `bpm` - Heart rate (beats/min)  
- `spo2` - Blood oxygen (%)
- `ecg` - Heart electrical activity (mV)
- `emg` - Muscle activity (mV)  
- `mpu` - Motion/acceleration (g)
- `user` - User identifier (1-4)
- `session` - Session type (0-3)

### `sleep_analysis_output/reports/`

#### **Individual Analysis** (`user1/`, `user2/`, `user3/`, `user4/`)
- `user_summary.md` - Complete individual analysis including:
  - Physiological changes from baseline
  - Session progression tracking
  - FFT frequency analysis results
  - Event detection summaries
  - Sleep quality scoring

#### **Global Summary** (`final_summary.md`)
**Master demonstration document** featuring:
- 📈 Cross-user comparative analysis
- 🎯 Key physiological insights  
- 🔬 Signal processing results
- 📊 Event detection statistics
- 🏆 Sleep quality rankings
- 📋 Technical methodology summary

### `sleep_analysis_output/visualizations/`

#### **Per-User Plot Collections** (`user1/`, `user2/`, `user3/`, `user4/`)

**Core Analysis Plots**:
- 📈 `raw_timeseries.png` - Complete physiological timeline
- 📊 `baseline_vs_sessions.png` - Statistical comparisons  
- 📉 `signal_distributions.png` - Data distribution analysis
- 🎯 `correlation_heatmap.png` - Parameter correlation matrix
- 💓 `hrv_trend.png` - Heart rate variability progression

**Frequency Analysis (FFT) Suite**:
- **ECG Spectrum**: `fft_ecg_user[X]_session[0-3].png` (4 plots per user)
- **EMG Spectrum**: `fft_emg_user[X]_session[0-3].png` (4 plots per user)  
- **Motion Spectrum**: `fft_mpu_user[X]_session[0-3].png` (4 plots per user)

**Total**: **17 plots per user × 4 users = 68 visualization files**

---

## 🎨 Visualization Highlights

### **Professional Plot Features**
- 🎨 **Consistent Color Coding**: Blue (baseline), Green/Orange/Red (sleep sessions)
- 📏 **Statistical Annotations**: Means, percentages, significance markers
- 📊 **Multi-Panel Layouts**: Efficient comprehensive views
- 🔍 **High Resolution**: Publication and presentation ready
- 📈 **Trend Indicators**: Clear progression and change visualization

### **Key Demonstration Plots**

#### **Raw Timeseries** 📈
Shows complete monitoring session with:
- All physiological parameters on synchronized timeline
- Clear session boundary markers
- Trend lines highlighting sleep state changes
- Real-time IoT data integration demonstration

#### **Baseline vs Sessions** 📊  
Demonstrates statistical analysis with:
- Box plots showing distribution changes
- Percentage change calculations
- Statistical significance testing
- Clear sleep state differentiation

#### **FFT Analysis** 🔬
Advanced signal processing demonstration:
- Frequency domain transformation
- Dominant frequency identification  
- Sleep state spectral characteristics
- Professional scientific visualization

#### **Correlation Heatmaps** 🎯
Physiological parameter relationships:
- Cross-parameter correlation analysis
- Color-coded correlation strength
- Statistical significance indicators
- Systems-level understanding demonstration

---

## 🚀 Demo Usage Instructions

### **For Presentations**
1. **Start with**: `reports/final_summary.md` for overall project overview
2. **Show Individual Users**: Navigate to specific `user[X]/user_summary.md`
3. **Visual Evidence**: Display key plots from `visualizations/user[X]/`
4. **Technical Deep-dive**: Reference FFT analysis and correlation plots

### **For Technical Review**  
1. **Data Quality**: Examine raw CSV files showing clean data collection
2. **Analysis Pipeline**: Reference methodology in report summaries
3. **Statistical Rigor**: Review correlation analysis and significance testing
4. **Signal Processing**: Demonstrate FFT analysis and frequency domain insights

### **For Student Learning**
1. **Complete Dataset**: Use raw data for hands-on analysis exercises
2. **Visualization Examples**: Study professional plotting techniques
3. **Analysis Templates**: Use report structure as project template
4. **Methodology Reference**: Learn from documented analysis pipeline

---

## 📋 Quick Access Guide

### **Essential Demo Files**
- 🏆 **Start Here**: `reports/final_summary.md`
- 👤 **User Examples**: `reports/user1/user_summary.md` 
- 📈 **Visual Impact**: `visualizations/user1/raw_timeseries.png`
- 🔬 **Technical Depth**: `visualizations/user1/fft_ecg_user1_session1.png`

### **Data Specifications**
- **Format**: CSV (UTF-8 encoded)
- **Size**: ~2.5 MB total dataset
- **Quality**: >95% completeness, <5% interpolated values
- **Sampling**: 15-second intervals, 1,600+ total points

### **Analysis Standards**
- **Statistical Methods**: Pearson correlation, IQR outlier removal
- **Signal Processing**: FFT analysis, moving average smoothing  
- **Visualization**: Professional publication-ready plots
- **Documentation**: Complete methodology and interpretation guides

---

## 🔗 Related Resources

**Main Analysis Code**: `/Code/Data_Analysis/sleep_analysis_main.py`  
**Technical Report**: `Sleep_Quality_Monitoring_System_Report.tex`  
**ThingSpeak Data**: [Channel 3188672](https://thingspeak.com/channels/3188672)  
**Complete Documentation**: `/Report/Collected_Data_And_Analysis/`  

---

## 📝 Demo Notes

**Generated**: December 2, 2025 06:11:45  
**Analysis System**: Automated Sleep Quality Monitoring Pipeline  
**Data Source**: ESP32 dual-unit IoT monitoring system  
**Status**: **Complete** - Ready for demonstration and evaluation  

---

*This demo collection represents a complete physiological monitoring study demonstrating advanced embedded systems, IoT integration, signal processing, and data analysis capabilities suitable for academic presentation and technical evaluation.*