# Health Data Pipeline & Analytics (iOS + Cloud)

An end-to-end health data platform that collects, processes, and analyzes multi-source health data from Apple HealthKit and wearable devices.

This project demonstrates the design of a scalable data pipeline integrating mobile systems, cloud infrastructure, and analytics workflows.

---

## Overview

- Developed an iOS application to collect health data from HealthKit and Bluetooth devices
- Designed a scalable ETL pipeline for data ingestion, transformation, and storage
- Integrated real-time synchronization with Firebase and Google Cloud Platform
- Enabled large-scale analytics using BigQuery

---

## System Architecture

```
HealthKit / BLE Devices
        ↓
  iOS App (SwiftUI)
        ↓
 Local Storage (Core Data)
        ↓
Firebase Realtime Database
        ↓
 Google Cloud Storage
        ↓
      BigQuery
        ↓
Analytics & Insights
```

---

## Key Features

### Data Collection

- Integrated Apple HealthKit APIs for:
  - Steps
  - Distance
  - Calories
  - Heart Rate
  - Sleep
- Supported Bluetooth-based data ingestion from wearable devices

### Data Pipeline (ETL)

- Implemented a structured ETL workflow:
  - **Extract**: HealthKit and BLE device data
  - **Transform**: normalization, aggregation, deduplication, and filtering
  - **Load**: Core Data → Firebase Realtime Database → Google Cloud Storage
- Processed over 645K health data points across the full pipeline

### Cloud Integration

- Firebase Realtime Database for real-time data synchronization
- Firebase Cloud Functions for automated data workflows
- Google Cloud Storage for scalable intermediate data storage
- BigQuery for large-scale analytical processing and querying

### Data Processing and Analytics

- Processed over 3K records daily in real time
- Designed workflows for trend analysis and user behavior insights
- Enabled data-driven health insights through cloud analytics

### Visualization

- Built interactive SwiftUI dashboards with time-series charts and aggregated metrics
- Implemented multi-granularity views: daily, weekly, monthly, and yearly
- Designed source-aware data prioritization logic for multi-device environments

---

## Tech Stack

**Mobile**

- Swift, SwiftUI
- Apple HealthKit
- Core Data
- CoreBluetooth

**Cloud & Backend**

- Firebase Realtime Database
- Firebase Cloud Functions
- Google Cloud Storage
- BigQuery

**Data Engineering**

- ETL pipeline design and implementation
- Data modeling and schema synchronization across systems
- Real-time data processing and deduplication

---

## Notes

This repository contains a simplified and sanitized version of the original project:

- Proprietary business logic has been removed
- Cloud credentials and internal service configurations are excluded
- The focus is on system design, data pipeline architecture, and core implementation patterns

---

## Highlights

- End-to-end data pipeline from mobile edge to cloud analytics
- Real-world scale: 645K+ data points processed, 3K+ daily records
- Integration of mobile systems, cloud infrastructure, and analytical tooling across a unified architecture

---

## Author

Yu-Chen Chiu
MS in Computer Engineering, New York University

---

## Summary

This project demonstrates the ability to design and implement scalable data systems, integrating data collection, processing, storage, and analytics across mobile and cloud environments.
