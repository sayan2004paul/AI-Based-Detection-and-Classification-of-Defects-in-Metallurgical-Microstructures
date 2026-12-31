# AI-Based-Detection-and-Classification-of-Defects-in-Metallurgical-Microstructures


AI-based detection and classification of defects in metallurgical microstructures. Major project, Department of Metallurgy and Materials Engineering, **IIEST** Shibpur.

Status: early prototype. The current version is a classical computer-vision baseline. It marks candidate regions, not confirmed defects, and has no trained ML model yet.

Problem

Manual inspection of micrographs needs expertise, is repetitive and can vary between observers. This project explores computer-assisted detection and measurement of features such as pores, inclusions and microcracks in steel.

Features Upload **PNG**, **JPG**, **TIFF** or **BMP** images (up to 25 megapixels) Detect dark, bright or both kinds of local intensity anomalies Adjustable detection settings Annotated image and candidate table with area, aspect ratio, contrast and priority score Optional diameter estimate in µm from a calibrated pixel size Export results as **PNG** and **CSV** How it works Grayscale + **CLAHE** Blur + background subtraction Robust **MAD** threshold Morphology Connected components + area filter Scoring + overlap suppression Overlay + **CSV** Tech stack

Python, OpenCV, NumPy, Pandas, Pillow, Streamlit

Getting started bash pip install streamlit opencv-python-headless numpy pandas pillow streamlit run fixed_app.py Known limitations In a sanity test on schematic images at default settings, the detector found 1 of 3 pores and missed the inclusions and crack. Grain boundaries merging with defects is the likely main cause. Not yet validated on real micrographs. Scratches, etching artefacts and uneven lighting may be marked as candidates. Not for material acceptance or safety decisions. Roadmap [ ] Separate grain boundaries from defect candidates [ ] Collect expert-labelled steel micrographs [ ] Train feature-based (**SVM** / Random Forest) and **CNN** classifiers [ ] Explore **YOLO** detection or U-Net segmentation [ ] Evaluate with specimen-level data splits Author

Sayan Paul, **IIEST** Shibpur Supervisor: Dr Malay Kundu
