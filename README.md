<p align="center">
  <a href="https://play.google.com/store/apps/dev?id=7086930298279250852" target="_blank">
    <img alt="KBY-AI: face recognition, liveness detection, and ID verification SDKs" src="https://github-production-user-asset-6210df.s3.amazonaws.com/125717930/246971879-8ce757c3-90dc-438d-807f-3f3d29ddc064.png" width=500/>
  </a>  
</p>

# Face Liveness Detection SDK for Android

This repository demonstrates real-time face liveness detection (face anti-spoofing) on Android using the KBY-AI Basic Face SDK. It helps mobile apps verify that a real person is in front of the camera, protecting eKYC, digital onboarding, and biometric authentication from spoofing.

## Resources

- 🆔 **ID Document Liveness Detection (Linux):** [Try Here](https://web.kby-ai.com)   <span><img src="https://github.com/kby-ai/.github/assets/125717930/bcf351c5-8b7a-496e-a8f9-c236eb8ad59e" alt="badge" width="36" height="20"></span>
- 🤗 **Hugging Face:** [Visit Here](https://huggingface.co/kby-ai)  
- 📚 **Products & Resources:** [Browse Here](https://github.com/kby-ai/Product)  
- 🛟 **Help Center:** [Read Here](https://docs.kby-ai.com)  
- 💼 **KYC Verification Demo (Android):** [Check It Out](https://github.com/kby-ai/KYC-Verification-Demo-Android)  
- 🙋‍♀️ **Docker Hub:** [Explore Here](https://hub.docker.com/u/kbyai)  

## NIST FRTE Evaluation

KBY-AI's face recognition algorithm is ranked among the top performers in the NIST Face Recognition Technology Evaluation (FRTE) 1:1, formerly known as FRVT. See the [NIST FRTE 1:1 report](https://pages.nist.gov/frvt/html/frvt11.html).

![KBY-AI results in the NIST FRTE 1:1 evaluation, 2024-12-20](https://github.com/user-attachments/assets/16b4cee2-3a91-453f-94e0-9e81262393d7)

### Face SDK (Mobile) Features

  | Basic (this repository)      |  Standard | Premium |
  |------------------|------------------|------------------|
  | <b>Face Detection</b>        | Face Detection    | Face Detection |
  | <b>Face Liveness Detection</b>        | Face Liveness Detection    | Face Liveness Detection |
  | <b>Pose Estimation</b>        | Pose Estimation    | Pose Estimation |
  |         | Face Recognition    | Face Recognition |
  |         |         | 68-Point Face Landmark Detection |
  |         |         | Face Quality Calculation |
  |         |         | Face Occlusion Detection |
  |         |         | Eye Closure Detection |
  |         |         | Age and Gender Estimation |

### Face SDK (Mobile) Repositories

  | No.      | Repository                                                                                                | SDK Details |
  |------------------|-----------------------------------------------------------------------------------------------------------|------------------|
  | ➡️        | <b>[Face Liveness Detection - Android](https://github.com/kby-ai/FaceLivenessDetection-Android)</b>       | <b>Basic SDK</b> |
  | 2        | [Face Liveness Detection - iOS](https://github.com/kby-ai/FaceLivenessDetection-iOS)                      | Basic SDK |
  | 3        | [Face Recognition + Face Liveness Detection - Android](https://github.com/kby-ai/FaceRecognition-Android) | Standard SDK |
  | 4        | [Face Recognition + Face Liveness Detection - iOS](https://github.com/kby-ai/FaceRecognition-iOS)                                   | Standard SDK |
  | 5        | [Face Recognition + Face Liveness Detection - Flutter](https://github.com/kby-ai/FaceRecognition-Flutter)                           | Standard SDK |
  | 6        | [Face Recognition + Face Liveness Detection - Ionic Cordova](https://github.com/kby-ai/FaceRecognition-Ionic-Cordova)              | Standard SDK |
  | 7        | [Face Recognition + Face Liveness Detection - React Native](https://github.com/kby-ai/FaceRecognition-React-Native)                 | Standard SDK |
  | 8        | [Face Attribute - Android](https://github.com/kby-ai/FaceAttribute-Android)                               | Premium SDK |
  | 9        | [Face Attribute - iOS](https://github.com/kby-ai/FaceAttribute-iOS)                                       | Premium SDK |
  | 10        | [Face Attribute - Flutter](https://github.com/kby-ai/FaceAttribute-Flutter)                               | Premium SDK |

> Looking for the server version? See the [KBY-AI product catalog](https://github.com/kby-ai/Product).

## Try the APK

### Google Play

<a href="https://play.google.com/store/apps/details?id=com.kbyai.facelivedemo" target="_blank">
  <img alt="Get it on Google Play" src="https://user-images.githubusercontent.com/125717930/230804673-17c99e7d-6a21-4a64-8b9e-a465142da148.png" height=80/>
</a>

## Performance Video

Watch the [demo video on YouTube](https://www.youtube.com/watch?v=qOAlsq6uba0) to see it in action.

[![Android face liveness detection demo video](https://img.youtube.com/vi/qOAlsq6uba0/0.jpg)](https://www.youtube.com/watch?v=qOAlsq6uba0)

## SDK License

This SDK requires a license for each application ID.

This code shows how to activate the SDK with your license key:

https://github.com/kby-ai/FaceLivenessDetection-Android/blob/f81f001b0a2f65330d2adaabc9b001003af9a112/app/src/main/java/com/kbyai/facelivedemo/CameraActivity.java#L69-L77

To request a license, contact the KBY-AI team:

🧙 **Email:** [contact@kby-ai.com](mailto:contact@kby-ai.com)</br>
🧙 **Telegram:** [@kbyaisupport](https://t.me/kbyaisupport)</br>
🧙 **WhatsApp:** [+1 (334) 840-2323](https://wa.me/+13348402323)</br>
🧙 **Discord:** [KBY-AI Community](https://discord.gg/dRQgmnEDR)</br>

## About SDK

### Setup

1. Copy the SDK (`libfacesdk` folder) to the root folder of your project.

2. Add the SDK to your project in `settings.gradle`.
```kotlin
include ':libfacesdk'
```

3. Add the dependency to your `build.gradle` file.
```kotlin
implementation project(path: ':libfacesdk')
```

### Initializing the SDK

**Step 1**

Activate the SDK with the license key you received.
```kotlin
FaceSDK.setActivation("...")
```

Returns `SDK_SUCCESS` if activation succeeds, or an error code otherwise.

**Step 2**

After activation, initialize the SDK.
```kotlin
FaceSDK.init(getAssets());
```
Returns `SDK_SUCCESS` if initialization succeeds, or an error code otherwise.

### Face Detection and Liveness Detection

A single function performs both face detection and face liveness detection:
```kotlin
FaceSDK.faceDetection(bitmap)
```

The function takes a `Bitmap`. It returns a list of `FaceBox` objects, each containing the face rectangle, liveness score, and face angles (`yaw`, `roll`, and `pitch`).

### Convert YUV to Bitmap

Camera frames are typically in YUV format. Use `yuv2Bitmap` to convert a YUV frame to a `Bitmap`:
```kotlin
Bitmap bitmap = FaceSDK.yuv2Bitmap(nv21, image.getWidth(), image.getHeight(), 7);
```
The parameters are:

1. The NV21 byte array containing the YUV data.
2. The width of the YUV frame.
3. The height of the YUV frame.
4. The conversion mode, which depends on the camera orientation.

Use this chart to choose the conversion mode:
```kotlin
 1        2       3      4         5            6           7          8

 888888  888888      88  88      8888888888  88                  88  8888888888
 88          88      88  88      88  88      88  88          88  88      88  88
 8888      8888    8888  8888    88          8888888888  8888888888          88
 88          88      88  88
 88          88  888888  888888
```
