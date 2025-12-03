# Figures Directory

This directory contains all the figures referenced in the Sleep Quality Monitoring System Report LaTeX document.

## Actual Plot Images (From Analysis)
- `raw_timeseries.png` - Multi-modal physiological signals for User 1
- `baseline_vs_sessions.png` - Baseline vs Sleep Sessions comparison
- `signal_distributions.png` - Signal distribution box plots
- `hrv_trend.png` - Heart Rate Variability trend analysis
- `correlation_heatmap.png` - Individual user correlation matrix
- `multi_user_bar_charts.png` - Multi-user comparative analysis
- `user_distributions.png` - Signal distribution comparison across users
- `scatter_relationships.png` - Bivariate scatter plot relationships
- `global_correlation_heatmap.png` - Population-level correlation matrix
- `fft_ecg_user1_session1.png` - ECG FFT analysis
- `fft_emg_user1_session1.png` - EMG FFT analysis
- `fft_mpu_user1_session1.png` - MPU motion FFT analysis
- `unit_a_hardware_photo.jpg` - Unit A hardware assembly (ESP32 + EMG + MPU6050)
- `unit_b_hardware_photo.jpg` - Unit B hardware configuration (ESP32 + ECG + SpO₂)
- `deployment_setup_photo.jpg` - Complete system deployment on subject
- `thingspeak_dashboard_screenshot.png` - ThingSpeak dashboard interface
- `system_block_diagram.png` - Complete system block diagram
- `combined_unit_a_b_circuit_diagram.png` - Unit A circuit diagram with ESP32 and EMG/MPU6050/ECG/SpO₂

## Usage Instructions for Overleaf
1. Upload all PNG files from this directory to your Overleaf project
2. Ensure the LaTeX document can find these images in the same directory as the .tex file
3. Replace placeholder hardware photos with actual project photos when available

## File Sources
- Individual user plots: `Demos/Data_And_Analysis/sleep_analysis_output/visualizations/user1/`
- Inter-user comparison plots: `Demos/Data_And_Analysis/sleep_analysis_output/reports/inter_user/`