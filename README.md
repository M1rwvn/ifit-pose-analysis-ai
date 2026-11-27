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
