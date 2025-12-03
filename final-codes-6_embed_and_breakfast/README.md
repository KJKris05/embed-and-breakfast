[![Review Assignment Due Date](https://classroom.github.com/assets/deadline-readme-button-22041afd0340ce965d47ae6ef1cefeee28c7c493a6346c4f15d667ab976d596c.svg)](https://classroom.github.com/a/Ei5Ot7FV)

# Sleep Quality Monitoring System — Small Naps in Academic Settings

### Team Number: 6 | Team Name: Embed And Breakfast

---

## 🎯 **System Overview**

**Dual ESP32 + Multi-Modal Sensors** for academic nap monitoring

- **Hardware**: 2x ESP32 + ECG + EMG + SpO₂ + MPU6050 motion
- **IoT**: Real-time ThingSpeak data (15-second uploads)
- **Analysis**: Python pipeline with FFT + event detection
- **Results**: 4 users, 16 sessions, 1,600+ data points

## 📁 **Repository Structure**

- **`Code/`**: ESP32 firmware + Python analysis (1,714 lines)
- **`Report/`**: LaTeX report PDF + complete dataset
- **`Demos/`**: 5-min video + photos + analysis results  
- **`Presentation/`**: PDF slides for academic evaluation

## 📊 **Key Results**

- **-15.7% heart rate** decrease during sleep
- **-29.4% motion** reduction in sleep sessions
- **482 SpO₂ events** + **915 movement episodes** detected
- **±2% accuracy** for all vital signs
- **>95% data reliability** across all sessions

## 🚀 **Quick Start**

```bash
# Program ESP32 units
Upload Code/ECG_Unit/ → ESP32 #1
Upload Code/EMG_Unit/ → ESP32 #2

# Run analysis
cd Code/Data_Analysis/
python sleep_analysis_main.py
```

**Live Data**: [ThingSpeak Channel 3188672](https://thingspeak.com/channels/3188672)

---

**Team**: Shreem Shukla, Kris Jain, Guntesh Singh, Khushi Dhingra  
**Status**: ✅ Complete | **Updated**: Dec 2, 2025
 