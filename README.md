# PPE Detection and Violation Monitoring using YOLO

This project detects Personal Protective Equipment (PPE) in construction-site videos using YOLO-based object detection. The workflow includes preparing annotated datasets, merging labels, splitting data for training, running YOLO predictions, and generating output videos/images with PPE violation information.

## Project Overview

The system focuses on detecting workers and safety equipment such as helmets, vests, and boots. It also uses body-part annotations such as head, torso, and legs to help reason about whether required PPE is present in the correct region of a person.

The final output highlights detections on video frames and records PPE violations such as missing helmet or missing vest.

## Folder Structure

```text
├── Notebook/
│   ├── BB Prediction.ipynb
│   ├── Class ID Renaming.ipynb
│   ├── File Renaming.ipynb
│   ├── Merging Label.ipynb
│   └── Train-Test Split.ipynb
│
├── Data/
│   └── sample/
│       ├── images/
│       └── labels/
│
├── Output/
│   ├── images/
│   ├── videos/
│   └── violation_logs/
│
├── Model Weights/
│   └── person.pt
│
└── README.md
```

## Notebooks

The notebooks contain the main project workflow:

- `File Renaming.ipynb`: standardizes frame and annotation filenames.
- `Class ID Renaming.ipynb`: updates YOLO class IDs in annotation files.
- `Merging Label.ipynb`: merges equipment labels and body-part labels into one annotation set.
- `Train-Test Split.ipynb`: splits the prepared dataset into training and validation data.
- `BB Prediction.ipynb`: runs YOLO prediction and exports detection results.

## Dataset

The full dataset is not included in this GitHub-ready folder because it contains many large videos (stock), extracted frames, labels, and generated training files.

Only a small sample is included in:

```text
Data/sample/
```

The complete project dataset contains:

- raw construction-site videos
- extracted video frames
- Roboflow PPE dataset export
- equipment annotations
- body-part annotations
- merged YOLO labels
- iterative training datasets

### Full Dataset

The complete project dataset is available on Google Drive:

[Download Full Dataset](https://drive.google.com/drive/folders/1AT0m-vYNU3dsDhvXK_ewa9iYtINVqmKf)

This folder contains the full data used in the project, including raw videos (stock), extracted frames, annotations, training data, model-related files, and generated outputs.


## Output

The `Output/` folder contains sample final results:

- output images showing detection results
- `Output/videos/out2.mp4`: final sample output video
- CSV violation logs for test videos

In the output video, each frame shows detected people and PPE-related objects with bounding boxes. The system also displays live summary counts on the top-left corner of the video frame.

Specially, the top-left corner shows counts such as:

- number of detected persons
- number of detected helmets
- number of detected vests
- number of detected boots or other PPE items, depending on the model output
- violation-related counts when PPE is missing

This top-left count overlay helps quickly understand the safety status of the scene without manually counting every bounding box. It gives a frame-level summary while the bounding boxes show where each person or PPE item is detected.

The violation CSV files contain entries such as:

```text
timestamp,track_id,violation_type
00:00:05,5,helmet
00:00:19,6,vest
```

This means the system detected a PPE violation for a tracked person at a specific timestamp.

## Model Weights

The final model weight file is included for verification:

- `Model Weights/person.pt`

## Tools and Libraries

Main tools used:

- Python
- YOLO / Ultralytics
- OpenCV
- Roboflow to annotat datasets
- Jupyter Notebook