# AI-Based Face Recognition Attendance System

An AI-based Python attendance system that identifies a student from a webcam image and appends their details and the current timestamp to a CSV file. It uses OpenCV for camera capture, `face_recognition` for face encodings and comparison, NumPy to select the closest match, and pandas to read and write records.

## AI-Based Face Recognition

This attendance system applies computer vision and machine learning to recognize students from facial images.

Artificial intelligence (AI) is the broad field of building systems that perform tasks such as recognizing people in images. Computer vision focuses on understanding images and video, while machine learning uses models learned from data. This project uses those techniques through the `face_recognition` library and its underlying dlib models.

The AI part works as follows:

1. **Detect faces:** The library locates faces in reference photos and the captured webcam frame.
2. **Extract facial features:** A pretrained deep learning model converts each detected face into a numerical face encoding (embedding).
3. **Compare identities:** The script compares the captured encoding with the stored reference encodings, selects the smallest distance, and accepts it when the distance is below `0.6`.
4. **Record attendance:** Regular Python logic writes the matched student's details and timestamp to the CSV file.

The project **uses pretrained AI models; it does not train a new model**. Adding student photos enrolls reference faces for comparison rather than retraining the model. Webcam capture, CSV handling, and the distance-threshold decision are supporting application logic.

The system combines Python, OpenCV, and pretrained face recognition models to automate attendance recording.

## Project files

| File | Purpose |
| --- | --- |
| `attendence_system.py` | Main script: loads reference faces, captures a frame, compares faces, and saves attendance. |
| `FulllDb.csv` | Student database containing details and reference image paths. |
| `attendance.csv` | Attendance output; records are appended without a header. |
| `img_1.jpg`, `img_3.jpg`, `img_5.jpg` | Included image assets; the CSV determines which images are loaded. |

The filenames above preserve the spelling used in the project.

## Requirements and installation

You need Python 3, a working webcam, and a desktop environment that can display OpenCV windows. A specific Python version and dependency versions are not pinned in this project.

Open a terminal in this project directory. On Windows, create a virtual environment and install the imported packages:

```powershell
python -m venv .venv
.\.venv\Scripts\python.exe -m pip install --upgrade pip
.\.venv\Scripts\python.exe -m pip install opencv-python numpy pandas face-recognition
```

`face-recognition` depends on `dlib`. If installation attempts to compile `dlib`, the environment may need CMake and a compatible C++ build toolchain. Installation is a separate step; dependencies are not bundled with this project.

## Prepare the student database

`FulllDb.csv` must contain these exact column names:

```csv
Roll No,Name,Age,Image Path
1001,Example Student,20,img_1.jpg
1002,Another Student,21,img_3.jpg
```

The rows above illustrate the format; replace them with your own student details and image paths.

- Use one row per student and a clear reference photo containing one face.
- Image paths can be absolute, or relative to the directory from which you run the script.
- Every row must point to a readable image with a detectable face. See the row-alignment limitation below before using the results.

## Run the application

Run this command from the project directory so the relative CSV and image paths resolve correctly:

```powershell
.\.venv\Scripts\python.exe attendence_system.py
```

1. The script loads student information and encodes the reference photos.
2. A window named **Webcam** displays the default camera feed.
3. Face the camera and press **q** while the webcam window is focused. This ends the preview and uses the last frame for recognition.
4. The script compares the first detected face against the reference faces.
5. If the closest face distance is below `0.6`, it appends attendance and prints `Attendance recorded for <name>.`
6. If no face is detected, it prints `No faces found.` If no match meets the threshold, it prints `No close match found.`

Each execution processes one captured frame and then exits. Run the script again for another capture.

## How recognition works

The script converts images from OpenCV's BGR color format to RGB before passing them to `face_recognition`. A face encoding is a numerical representation of facial features. Reference encodings are generated again whenever the script starts; no trained model file is saved by this project.

`face_recognition.face_distance()` calculates distances between the captured encoding and the known encodings. `np.argmin()` selects the smallest distance, and the script accepts it only when it is less than `0.6`. This value is a distance threshold, not a confidence percentage. Lowering it makes matching stricter; recognition quality also depends on lighting, pose, and reference images.

### Main functions

| Function | Explanation |
| --- | --- |
| `load_and_encode_image(image_path)` | Reads an image, converts it to RGB, and returns detected face encodings; returns an empty list if the image cannot be read. |
| `load_known_faces(data_csv)` | Reads the student CSV and stores the first detected encoding from each usable image. |
| `capture_image_from_webcam()` | Opens camera index `0`, displays the preview, and returns the last frame after **q** is pressed or frame reading stops. |
| `save_attendance_record(record, output_csv)` | Appends one record using pandas with `header=False` and `index=False`. |

## Attendance output

Records are written in this order:

```text
Roll No,Name,Age,Timestamp
```

For example, an appended data row looks like:

```csv
1001,Example Student,20,2026-12-07 09:30:00.123456
```

The script does **not** write the column-header row. The included `attendance.csv` starts with a data record. When importing it into another program, supply the four column names yourself. The timestamp comes from the computer's local clock via `pd.Timestamp.now()` and has no explicit timezone.

## Configuration

Edit these values in `attendence_system.py` when needed:

| Setting | Current value | Purpose |
| --- | --- | --- |
| `data_csv` | `FulllDb.csv` | Student database path. |
| `attendance_csv` | `attendance.csv` | Attendance output path. |
| `cv2.VideoCapture(0)` | Camera index `0` | Chooses the webcam. |
| Match condition | Distance `< 0.6` | Controls acceptance of the closest face. |

## Current limitations and troubleshooting

- **Student row alignment:** When a reference image is unreadable or contains no detectable face, its encoding is skipped but its CSV row remains. The code later uses the encoding index to select a CSV row, which can associate a match with the wrong student. Ensure every reference row produces an encoding until the code is changed to keep encodings and student rows aligned.
- **No usable reference faces:** Selecting the closest match can fail if the known-encoding list is empty. Check all reference image paths and face visibility.
- **Camera failures:** The script does not safely handle all camera-open or frame-read failures. Check camera permissions, close other applications using the camera, and adjust the camera index if needed.
- **Multiple faces:** Only the first encoding from each reference image and the first face in the captured frame are used. Capture one student at a time.
- **Duplicate attendance:** Every successful run appends another record. There is no daily duplicate check, check-in/check-out logic, or attendance-session management.
- **File errors:** Missing CSV files, incorrect column names, and output files locked by another application can cause exceptions. Verify the working directory and close the output file in spreadsheet software before running.
- **Recognition errors:** Poor lighting, unclear photos, and pose changes can affect matches. Review attendance results before relying on them.

Student photos and attendance records contain personal information. Use reference images with permission and control access to the project data.


