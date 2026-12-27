<p align="center">
  <img alt="header" src="https://shieldcn.dev/header/graph.svg?title=Ryan%27s+MIT+Portfolio&amp;mode=dark" />
</p>

<p align="center">
  <a href="https://github.com/ryanbjorkdeveloping/noctis-imaging-website"><img alt="Custom badge" src="https://shieldcn.dev/badge/NOCTIS IMAGING.svg?color=525252" /></a>
  <a href="https://github.com/ryanbjorkdeveloping/Volleyball-Computer-Vision-Tracker"><img alt="badge" src="https://shieldcn.dev/badge/Volleyball Computer Vision Tracker.svg" /></a>
</p>

# Overview:
Hello world! Welcome to my MIT Portfolio GitHub repository. Here, I have two projects that I choose to showcase, including both NOCTIS Imaging and the Volleyball Computer Vision Tracker.

### Volleyball Computer Vision Tracker:
As a volleyball player obsessed with data, I wanted to find out my opponents' tendencies, make a more automated form of reffing, and help youth athletes with their own form and their own game by putting where they hit. Right now, the set-up works with a dual Raspberry Pi camera setup on each side of the court. It computes triangulation math to track the ball in real time and show it on a 3D mapping of the court and where its position is relative to the court.

### NOCTIS IMAGING:
Ever wanted to know what was out in space? Trillions of objects just out there, waiting to be discovered. Classified. Booked. Ready for exploration. With Noctis, thousands of objects are classified, with hundreds of thousands of  while no new novel discoveries were found, it takes an existing set of ML models and puts them into a pipeline for classification. Then, noctisimaging.com showcases all of my findings on a showcase website.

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
| [Demo video](https://youtu.be/L23oIHZE14w) | Demonstrates the prototype and tracking setup. |
| Claude Code | Helped turn the tracking math into software, configure the ball detector, debug problems, plan the project, manage version control, and draft the reviewed documentation. |

# NOCTIS Imaging:

<p align="left">
  <a href="https://noctisimaging.com"><img alt="Website Link" src="https://shieldcn.dev/badge/Website Link.svg" /></a>
  <a href="https://github.com/ryanbjorkdeveloping/noctis-imaging-website"><img alt="GitHub Repository" src="https://shieldcn.dev/badge/Github Repository.svg?color=636363" /></a>
</p>

| What's Used | What it does |
| --- | --- |
| ZTF difference images | Provides public time-series sky observations for finding changes between survey visits. |
| IRSA and ZTF/ztfquery | Supplies and downloads public ZTF image data and science metadata. |
| Python 3 and Jupyter Notebooks | Runs the data pipeline and was used to develop and test stages interactively. |
| astropy | Reads astronomical FITS data and uses WCS coordinates for alignment and sky measurements. |
| reproject | Aligns separate sky exposures onto the same pixel grid. |
| photutils | Measures detection backgrounds, sources, fluxes, positions, and noise. |
| NumPy | Handles image arrays, catalog data, vectors, and numerical calculations. |
| scikit-image | Supports image processing tasks such as filtering, segmentation, and shape analysis. |
| ois and PyZOGY | Provides alternative optimal image-subtraction methods for generating difference images. |
| OpenCV | Supports image processing and the separate close-up object-detection track. |
| braai | Scores ZTF detections as real astronomical sources or bogus subtraction artifacts. |
| ALeRCE stamp classifier | Classifies individual image stamps into astronomical object types. |
| ALeRCE light-curve classifier | Uses brightness changes over time to classify variable sources. |
| DeepStreaks | Detects and scores streak-like fast-moving objects such such as asteroids and satellites. |
| TensorFlow and Keras | Runs TensorFlow-based pretrained astronomical classifiers. |
| PyTorch, torchvision, and Ultralytics | Provide the deep-learning framework and supporting image/model tools. |
| scikit-learn | Runs machine-learning utilities and the light-curve forest used for classification. |
| SkyBoT | Cross-checks detected moving objects against catalogued Solar System objects. |
| JPL Horizons | Supplies independent asteroid positions and orbital ephemerides for validation. |
| SIMBAD | Provides reference information for known astronomical objects and catalogs. |
| Pan-STARRS | Supplies another public sky survey source for comparison and enrichment. |
| astroquery | Connects the pipeline to astronomical archive and catalog services. |
| FASTAVRO and cramjam | Process and compact astronomical alert and survey data. |
| SQLite | Stores pipeline detections, harvest results, tracks, classifications, and survey metadata. |
| python-dotenv | Loads local configuration such as the downloaded ZTF data location. |
| HTML, CSS, and JavaScript | Builds the static difference viewer, survey map, object pages, tutorials, and results UI. |
| Aladin Lite | Displays survey positions and sky coverage in the browser. |
| Cloudflare Pages and R2 | Hosts the static website and serves the site's exported survey data. |
| Claude Code | Scaled the tested Jupyter notebooks into the full pipeline, then helped implement features, debug code, plan architecture, manage version control, and write documentation. |
