# Requirements Document: AR Waste Warriors

## 1. Project Overview

An AR and AI-powered mobile game that gamifies waste collection by visualizing garbage as demons/bacteria that users must defeat by properly disposing of waste in real or virtual dustbins. The app includes smart bin tracking, capacity monitoring, and municipal data integration.

---

## 2. Core Objectives

- Encourage real-world waste collection through gamification
- Educate users about health and environmental impacts of improper waste disposal
- Reward users for proper waste management practices
- Create an engaging AR experience that blends virtual and physical interactions
- Help users locate nearby garbage bins efficiently
- Monitor bin capacity to prevent overflow
- Provide actionable data to municipal corporations for infrastructure planning

---

## 3. Functional Requirements

### 3.1 AR Visualization

**FR-1.1**: The app shall use the device camera to detect garbage in the real world using AR.

**FR-1.2**: The app shall overlay virtual demons/bacteria on detected garbage piles.

**FR-1.3**: The demon's appearance shall vary based on the type and amount of garbage detected.

**FR-1.4**: The app shall display information overlays showing health issues, diseases, and environmental impact.

### 3.2 Garbage Detection & Classification

**FR-2.1**: The app shall use AI/ML to identify and classify different types of garbage.

**FR-2.2**: The app shall detect garbage piles of varying sizes.

**FR-2.3**: The app shall recognize individual small garbage items.

### 3.3 Bin Geotagging & Discovery

**FR-3.1**: The app shall display a map showing nearby garbage bins with their locations.

**FR-3.2**: The app shall show bin types on the map.

**FR-3.3**: The app shall provide navigation to the nearest appropriate bin.

**FR-3.4**: The app shall display distance to each bin from user's current location.

**FR-3.5**: Users shall be able to report new bin locations for verification.

**FR-3.6**: The app shall filter bins by type based on the garbage user is carrying.

**FR-3.7**: The app shall show real-time bin capacity status on the map.

### 3.4 Bin Capacity Monitoring

**FR-4.1**: The app shall use AI to analyze bin fill level when user approaches a bin.

**FR-4.2**: The app shall categorize bin capacity as Empty, Moderate, Nearly Full, Full, or Overflowing.

**FR-4.3**: The app shall warn users when approaching a full or overflowing bin.

**FR-4.4**: The app shall suggest alternative nearby bins when current bin is full.

**FR-4.5**: The app shall allow users to report bin capacity status manually.

**FR-4.6**: The app shall track bin capacity over time for pattern analysis.

**FR-4.7**: The app shall prevent users from disposing garbage in overflowing bins.

### 3.5 Dual Interaction Modes

**FR-5.1**: The app shall allow users to physically pick up real garbage and place it in a real dustbin.

**FR-5.2**: The app shall use AI to verify proper disposal and bin capacity.

**FR-5.3**: The app shall provide real-time feedback if garbage is not disposed of properly.

**FR-5.4**: Real-world disposal shall defeat demons significantly faster than virtual mode.

**FR-5.5**: The app shall allow users to virtually pick up garbage through touch gestures.

**FR-5.6**: The app shall support drag-and-drop mechanics for virtual disposal.

### 3.6 Game Mechanics

**FR-6.1**: Each garbage pile shall spawn a demon with health points.

**FR-6.2**: Demon health shall decrease when garbage is collected.

**FR-6.3**: The app shall award points based on collection method, speed, and proper segregation.

**FR-6.4**: The app shall track comprehensive user statistics.

### 3.7 Educational Component

**FR-7.1**: The app shall display disease information for each garbage type.

**FR-7.2**: The app shall show environmental impact data.

**FR-7.3**: The app shall educate users about consequences of overflowing bins.

### 3.8 Rewards System

**FR-8.1**: The app shall maintain a points system for user actions.

**FR-8.2**: The app shall provide a rewards catalog where users can redeem points.

**FR-8.3**: The app shall award bonus points for reporting accurate bin capacity.

### 3.9 Municipal Data Integration

**FR-9.1**: The app shall collect anonymized data on bin usage, capacity patterns, and overflow incidents.

**FR-9.2**: The app shall generate analytics reports showing high-traffic locations and infrastructure gaps.

**FR-9.3**: The app shall provide a dashboard for municipal corporations to view real-time bin status.

**FR-9.4**: The app shall recommend new bin locations and size upgrades based on data analysis.

**FR-9.5**: The app shall maintain data privacy by anonymizing user information.

### 3.10 AI Verification System

**FR-10.1**: The app shall use computer vision to verify real-world garbage pickup.

**FR-10.2**: The app shall detect if garbage is being placed in the correct bin type.

**FR-10.3**: The app shall analyze bin fill level using image recognition.

**FR-10.4**: The app shall provide corrective feedback when improper disposal is detected.

---

## 4. Non-Functional Requirements

### 4.1 Performance

**NFR-1.1**: AR rendering shall maintain at least 30 FPS.

**NFR-1.2**: Garbage detection shall occur within 2 seconds.

**NFR-1.3**: AI verification shall provide feedback within 3 seconds.

**NFR-1.4**: Bin capacity analysis shall complete within 2 seconds.

**NFR-1.5**: Map with bin locations shall load within 3 seconds.

### 4.2 Compatibility

**NFR-2.1**: The app shall support ARCore and ARKit.

**NFR-2.2**: The app shall work on devices with minimum Android 8.0 / iOS 13.0.

### 4.3 Privacy & Security

**NFR-3.1**: The app shall not store or transmit user camera footage without consent.

**NFR-3.2**: Location data shall be anonymized for reports.

**NFR-3.3**: User data shall be encrypted in transit and at rest.

### 4.4 Data & Analytics

**NFR-4.1**: The app shall sync bin capacity data every 5 minutes.

**NFR-4.2**: Municipal analytics shall update hourly.

**NFR-4.3**: Reports shall be exportable in CSV and PDF formats.

---

## 5. User Stories

**US-1**: As a user, I want to see virtual demons on garbage piles so that I'm motivated to clean them up.

**US-2**: As a user, I want to see nearby bins on a map so that I can easily find where to dispose garbage.

**US-3**: As a user, I want to know if a bin is full before walking to it so that I don't waste time.

**US-4**: As a user, I want to be warned about overflowing bins so that I can choose a cleaner alternative.

**US-5**: As a municipal officer, I want to see which bins overflow frequently so that I can plan better infrastructure.

**US-6**: As a municipal officer, I want recommendations for new bin locations so that I can optimize waste management.

---

## 6. Success Metrics

- Number of active users
- Total garbage collected
- Number of bins geotagged
- Accuracy of capacity reporting
- Municipal adoption rate
- Infrastructure improvements implemented
