<p align="center">
  <img alt="header" src="https://shieldcn.dev/header/graph.svg?title=Ryan%27s+MIT+Portfolio&amp;mode=dark" />
</p>

<p align="center">
  <a href="https://github.com/ryanbjorkdeveloping/noctis-imaging-website"><img alt="Custom badge" src="https://shieldcn.dev/badge/NOCTIS IMAGING.svg?color=525252" /></a>
  <a href="https://github.com/ryanbjorkdeveloping/Volleyball-Computer-Vision-Tracker"><img alt="badge" src="https://shieldcn.dev/badge/Volleyball Computer Vision Tracker.svg" /></a>
</p>

# Overview:
Hello world! Welcome to my MIT Portfolio GitHub repository. Here, I have two projects that I chose to showcase, including both NOCTIS Imaging and the Volleyball Computer Vision Tracker.

### Volleyball Computer Vision Tracker:
As a volleyball player obsessed with data, I wanted to find out my opponents' tendencies, hopefully make a more automated form of reffing, and help youth athletes with their own form and their own game by showing them where they hit. Right now, the set-up works with a dual Raspberry Pi camera setup on each side of the court. It computes triangulation math to track the ball in real time and show it on a 3D mapping of the court and where its position is relative to the court.

### NOCTIS IMAGING:
Ever wanted to know what was out in space? Trillions of objects just out there, waiting to be discovered. Classified. Booked. Ready for exploration. With NOCTIS, 666,811 detections from public ZTF telescope data are sorted and classified by putting existing pretrained ML models into one pipeline. While no new discoveries were found, it blindly recovered a known asteroid, 2019 BE5, proving the pipeline works. Then, noctisimaging.com showcases all of my findings.

# Volleyball Computer Vision Tracker:

<p align="left">
  <a href="https://github.com/ryanbjorkdeveloping/Volleyball-Computer-Vision-Tracker"><img alt="GitHub Repository" src="https://shieldcn.dev/badge/Github Repository.svg?color=636363" /></a>
</p>

| What's Used | What it does |
| --- | --- |
| Python 3 | Runs the camera, calibration, ball-detection, triangulation, and display code. |
| OpenCV | Detects the ball and court, calibrates the cameras, estimates camera position, and performs triangulation. |
| NumPy | Handles vectors, matrices, curve fitting, and the math behind 3D position calculations. |
| Matplotlib | Displays tracking results and plots the simulated 3D ball paths. |
| Picamera2 | Controls the Arducam cameras and captures video from each Raspberry Pi. |
| Raspberry Pi 4 (2) | Runs one camera and its ball-detection software on each side of the court. |
| Arducam 12MP IMX708 Wide Camera Module | Provides high-resolution camera video for the two-view tracking setup. |
| Raspberry Pi OS and Imager | Provides the operating system and tools used to install and configure both Raspberry Pis. |
| SSH | Allows remote setup and control of the Raspberry Pis and their software. |
| MacBook | Receives tracking data, calculates the combined 3D position, and serves as the time server and display. |
| chrony | Synchronizes clocks between the Raspberry Pis and the MacBook for consistent timing. |
| Calibration photos and sandbox simulations | Calibrate camera views and test ball paths without requiring a full live court. |
| Mark's power tools and camera-box materials | Used to build the physical camera housing for the court setup. |
| Tripod | Holds the camera enclosure and keeps both camera views stable and repeatable. |
| [Inspiration video](https://youtu.be/L23oIHZE14w) | One-camera tennis-ball tracking video that inspired the project. |
| YOLO (pretrained object detection) | First attempt at ball detection; replaced with OpenCV logic because it ran better on the Raspberry Pis. Not in the current code. |
| Shree K. Nayar's computer vision lectures (Columbia) | Taught me the camera calibration and triangulation concepts used in the tracker. |
| Claude Code | Helped turn the tracking math into software, configure the ball detector, debug problems, plan the project, manage version control, and draft the reviewed documentation. |
| GitHub Copilot | Helped with some README edits, which I reviewed. |

# NOCTIS Imaging:

<p align="left">
  <a href="https://noctisimaging.com"><img alt="Website Link" src="https://shieldcn.dev/badge/Website Link.svg" /></a>
  <a href="https://github.com/ryanbjorkdeveloping/noctis-imaging-website"><img alt="GitHub Repository" src="https://shieldcn.dev/badge/Github Repository.svg?color=636363" /></a>
</p>

| What's Used | What it does |
| --- | --- |
| Zwicky Transient Facility (ZTF) images via IRSA | Public telescope science, reference, and difference images used to identify changes in the sky over time. |
| braai (pretrained VGG6 CNN) | Scores detections as likely real astronomical sources or image-subtraction artifacts. |
| ALeRCE stamp classifier (pretrained CNN) | Classifies astronomical objects from image cutouts. |
| ALeRCE light-curve classifier (pretrained random forest) | Classifies sources from how their brightness changes over time. |
| DeepStreaks (pretrained CNNs) | Scores streak-shaped detections to help identify fast-moving objects. |
| ztfquery, Astropy, reproject, and photutils | Download and read survey images, align them on a common sky grid, detect sources, and measure their properties. |
| ois and PyZOGY | Image-subtraction methods tested in the notebooks; the final pipeline uses ZTF's own difference images instead. |
| NumPy, SciPy, pandas, and scikit-image | Support numerical calculations, image processing, data tables, and source deblending. |
| TensorFlow/Keras, h5py, and scikit-learn | Run pretrained classifiers, load their model weights, and evaluate classification results. |
| OpenCV and Pillow | Support the separate close-up image detectors and cutout/image generation. |
| ALeRCE, SkyBoT, JPL Horizons, SIMBAD, and Pan-STARRS | Supply classifications, known-object cross-checks, asteroid positions, catalog references, and star/galaxy information. |
| astroquery, alerce, requests, and ephem | Connect to astronomy services and provide coordinates and metadata needed by lookups and classifiers. |
| fastavro and cramjam | Read and process ZTF alert packets. |
| SQLite | Stores survey detections, measurements, classifications, and moving-object tracks. |
| HTML, CSS, JavaScript, Aladin Lite, WebGL2, Canvas, SVG, and Web Audio | Build the static site, interactive sky viewer, data visualizations, and sound features. |
| Cloudflare Workers, R2, and rclone | Serve the website and host/sync its exported image data. |
| Python, JupyterLab, Bash, curl, Git, and GitHub | Support development, notebook-based experiments, environment setup, scripts, and version control. |
| Claude Code | Helped scale tested Jupyter notebooks into the full pipeline, debug and plan the project, and write documentation. |
| GitHub Copilot | Helped with some README edits, which I reviewed. |
