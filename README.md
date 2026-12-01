# LUMI AI Camera — Android starter project

Native Android source project using Kotlin, CameraX and Google ML Kit Object Detection.

## Included
- Camera permission and live CameraX preview
- Back/front camera switching
- Hardware-supported zoom and exposure compensation controls
- On-device ML Kit streaming object detection/classification
- Basic live subject placement guidance
- Full-quality JPEG capture to Pictures/LUMI

## Build
1. Open this folder in Android Studio (Ladybug or newer).
2. Install Android SDK 35 and a JDK 17-compatible Gradle environment.
3. Allow Gradle to sync dependencies.
4. Connect an Android phone, enable USB debugging, and Run `app`.

## Important limitations
This is a buildable starter source project, not a signed APK. The current AI uses ML Kit's on-device object detector; it does not yet provide learned photographic composition scoring, semantic scene understanding, or generative photo restoration. Exposure controls depend on camera hardware. The enhancement pipeline is a planned next stage and is not falsely represented as included.

No image is uploaded by this app. ML Kit Object Detection runs on-device.
