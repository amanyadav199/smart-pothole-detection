# Smart Pothole Detection using YOLOv8

Real-time AI system that detects potholes in road images and videos, marks them with bounding boxes and confidence score, and generates a report. Built to help identify damaged roads faster and support road maintenance.

**Live Demo:** [smart-pothole-detection-roi2.onrender.com](https://smart-pothole-detection-roi2.onrender.com)

## Features
- Pothole detection in uploaded road images and videos
- Bounding box with confidence score on every detected pothole
- Detection history saved in database
- PDF report generation of detected potholes
- User login system
- Live deployment on Render

## Tech Stack
- **AI Model:** YOLOv8 (Ultralytics), OpenCV
- **Backend:** Python, Flask
- **Frontend:** HTML, CSS, JavaScript
- **Database:** SQLite
- **Deployment:** Render

## How It Works
1. User logs in and uploads a road image or video
2. The trained YOLOv8 model (`best.pt`) detects potholes in each frame
3. Detected potholes are marked with bounding boxes and confidence score
4. Results are saved in the database and can be downloaded as a PDF report

## Project Structure
- `app.py` - Main Flask application
- `best.pt` - Trained YOLOv8 model weights
- `database.py` - Database handling
- `report_generator.py` - PDF report generation
- `templates/` - HTML pages
- `static/` - CSS and JavaScript files
- `requirements.txt` - Python dependencies

## How to Run Locally
1. Clone the repository
   git clone https://github.com/amanyadav199/smart-pothole-detection.git
2. Go to the project folder
   cd smart-pothole-detection
3. Install dependencies
   pip install -r requirements.txt
4. Run the app
   python app.py
5. Open in browser
   http://127.0.0.1:5000

## Author
**Aman Yadav**
- **GitHub:** [github.com/amanyadav199](https://github.com/amanyadav199)
- **LinkedIn:** [linkedin.com/in/aman-yadav](https://www.linkedin.com/in/aman-yadav)
- **Email:** [yyadavaman19@gmail.com](mailto:yyadavaman19@gmail.com)

## Screenshots
![Pothole](image.png)
