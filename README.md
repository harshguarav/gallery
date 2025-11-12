# 📸 Flutter Photo App with Firebase

A beautiful and functional **Photo App** built using **Flutter** and **Firebase**, featuring image upload, preview, and download capabilities.  
This project demonstrates Firebase integration with modern Flutter UI components.

---

## 🚀 Features

✅ Pick image from gallery  
✅ Confirm and upload image to Firebase  
✅ Retrieve and display images from Firebase  
✅ Show images in a clean grid layout  
✅ Tap to preview image in full screen  
✅ Download images to device storage  

---

## 🧩 Packages Used

| Package | Description |
|----------|--------------|
| [firebase_storage](https://pub.dev/packages/firebase_storage) | Upload & retrieve images from Firebase Storage |
| [cloud_firestore](https://pub.dev/packages/cloud_firestore) | Store and read image data from Firestore |
| [image_picker](https://pub.dev/packages/image_picker) | Pick image from gallery |
| [staggered_grid_view](https://pub.dev/packages/flutter_staggered_grid_view) | Display images in a stylish grid layout |
| [photo_view](https://pub.dev/packages/photo_view) | Full-screen image preview with zoom |
| [image_downloader](https://pub.dev/packages/image_downloader) | Download image to device |
| [transparent_image](https://pub.dev/packages/transparent_image) | Use placeholders while loading images |

---

## 🏗️ App Flow

1. **Select Image** – Choose image from gallery using `ImagePicker`.  
2. **Upload Image** – Confirm and upload to **Firebase Storage**.  
3. **Store Metadata** – Save download URL in **Firestore**.  
4. **Display Images** – Retrieve URLs and show in **StaggeredGridView**.  
5. **Preview Image** – Tap to open full-screen view with **PhotoView**.  
6. **Download Image** – Save image locally using **ImageDownloader**.  

---

## ⚙️ Installation & Setup

### Prerequisites
- Flutter SDK (v3.0 or above)
- Firebase project (with Firestore & Storage enabled)
- Android Studio / VS Code setup

### Steps

1. **Clone this repository**
   ```bash
   git clone https://github.com/yourusername/photo_app_flutter.git
   cd photo_app_flutter
