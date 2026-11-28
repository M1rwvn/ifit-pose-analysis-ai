# iFit: AI Fitness Coach (Pose Trainer + Meal Planner)

A Flask-based fitness project with two parts: a webcam exercise trainer that counts reps with voice feedback, and a meal and calorie planner.

## What it does

**Pose trainer (`train.py`, `train.html`)**: reads your webcam with a YOLO11 pose model (`yolo11n-pose.pt`, included), computes joint angles, counts push-ups and arm raises, and speaks feedback (`pyttsx3`). Modes: normal, combine, push-up.

**Meal planner (`app.py`, `meals.py`, `main.html`)**: takes age, gender, height, weight, activity level and goal (lose or gain weight), estimates daily calorie needs, and suggests meals with portion sizes from `ingredients_data.json`. Runs on port 5005.

Other files: `pose.py` is an earlier MediaPipe prototype, `collect_pose_data.py` records pose samples to CSV (`pose_data.csv` is empty, so no model is trained from data), `recovery.py` and `BioAge.html` are experiments.

## Quick start

Needs Python 3.9+ and a webcam for the trainer.

```bash
git clone https://github.com/M1rwvn/ifit-pose-analysis-ai
cd ifit-pose-analysis-ai
pip install -r requirements.txt flask
python app.py      # meal planner at http://localhost:5005
python train.py    # pose trainer
```

## Status and limits

- No measured accuracy: rep counting uses fixed angle thresholds, not a trained classifier, and was not benchmarked.
- The meal planner gives general estimates, not medical or dietary advice.
- `requirements.txt` was missing `flask` and lists `pyaudio`, which needs system audio libraries to install.
- An earlier README described a scikit-learn prediction pipeline and a Jupyter workflow. Neither exists in the code, so it was removed.
- The repo carries design assets and fonts (about 10 MB with the 6 MB model). Nothing was removed.

## License

MIT, see `LICENSE`. Fonts (Poppins, Archivo Black) keep their own open licenses.

## Screenshots

The landing page and the calculators are static pages rendered as committed; the meal planner screenshot is the Flask app (`app.py`) running locally with a real generated plan.

### Landing page (`web1.html`)

![iFit landing page: hero with the trainer character and the five feature cards](docs/screenshots/landing-page.png)

### Meal planner (`app.py` + `main.html`, running locally)

Real run with age 21, male, 175 cm, 70 kg, moderately active, goal "lose weight", 4 meals:

![Meal planner form with those inputs filled in](docs/screenshots/meal-planner-form.png)

![Generated plan: 2125 kcal target with breakfast, lunch, snack and dinner picked from ingredients_data.json](docs/screenshots/meal-planner-result.png)

### Biological Age calculator (`BioAge.html`)

![Biological Age calculator form](docs/screenshots/bioage-calculator.png)

The pose trainer (`train.py` / `train.html`) needs a webcam, so it has no screenshot here.

### Design assets in this repo

Used on the landing page (`web1.html`):

| Asset | Shows | Where on the page |
|---|---|---|
| <img src="image-removebg-preview%20%2813%29%20%281%29.png" width="100"> | 3D trainer character lifting dumbbells | hero image |
| <img src="dumbbell.png" width="60"> | heart, pulse line and dumbbell icon | "Biological Age" card |
| <img src="exercise.png" width="60"> | hand gripping a dumbbell icon | "Recorded Training Plans" card |
| <img src="healthy-food.png" width="60"> | milk, apple and bread icon | "Smart Meal Plans" card |
| <img src="exercise%20%281%29.png" width="60"> | cartoon trainer lifting a barbell icon | "AI Form correction" and "AI Exercise Counter" cards |

Committed but not referenced by the current pages:

| Asset | Shows |
|---|---|
| <img src="35707069711%20%281%29.png" width="100"> | the same trainer character, large version |
| <img src="O15_31.png" width="60"> | trainer character, small PNG |
| <img src="O15_31.jpg" width="60"> | trainer character, small JPG |
| <img src="image-removebg-preview%20%2813%29.png" width="100"> | trainer character cutout (the landing page uses the larger "(1)" copy) |
| <img src="Saly-1.png" width="100"> | 3D illustration: person riding a rocket with a laptop |
| <img src="Saly-38.png" width="100"> | 3D illustration: figure with a laptop |
| <img src="Saly-44.png" width="100"> | 3D illustration: globe with location pins |
| <img src="health.webp" width="60"> | 3D icon: diet checklist with a carrot |
| <img src="hhh.webp" width="60"> | 3D icon: alarm clock |
