# 📱 XR Image Tracking AR Experience using Unity + AR Foundation

This project is an **Augmented Reality (AR)** application built using **Unity**, **AR Foundation**, and **ARCore**, designed to deliver immersive content by recognizing real-world images and projecting videos directly on top of them in real-time.

---

## 🔍 Project Overview

- **Type**: Augmented Reality (Image Tracking)
- **Engine**: Unity (2021.3 LTS or higher recommended)
- **Framework**: AR Foundation
- **Platform**: Android (ARCore)
- **Core Concept**: Display a video overlay when a specific image is recognized by the camera in the real world.

---

## 🎯 Key Features

- 🖼️ **Image Recognition**: Detects predefined physical images in the environment
- 🎥 **Video Overlay**: Plays a video directly over the recognized image, creating a holographic effect
- 📱 **ARCore Integration**: Utilizes Google's ARCore for device tracking and image detection
- 🛠️ **AR Foundation Setup**: Cross-platform support (can be extended to iOS with ARKit)
- 📐 **Real-world Alignment**: Accurate plane alignment and scaling of video to match the detected image

---

## 🛠️ Tech Stack

- **Unity** (2021.3 LTS or newer)
- **AR Foundation** (4.2+)
- **ARCore XR Plugin**
- **Video Player Component**
- **Image Tracking Subsystem**

---

## 🔧 How It Works

1. The app scans the environment using the device camera.
2. When a **target image** from a reference library is detected,
3. A **video** is automatically played on top of the detected image, aligned to match the real-world physical dimensions.
4. If the image is lost (out of frame), the video is paused or hidden.

---



