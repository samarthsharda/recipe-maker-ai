# Recipe Maker AI

Recipe Maker AI is a local Python prototype that takes a food image and generates a recipe-style output with ingredients, cooking steps, calorie/macros estimate, allergy notes, shopping list, and a voice-assistant script.

## Important Limitation

This project currently uses a lightweight local pretrained food classifier based on Food-101/OpenVINO. It works better for many western/global Food-101 dishes such as pizza, pasta, sushi, pancakes, samosa, tacos, and similar categories.

It can struggle with Indian dishes that are not present in Food-101, such as chole poori, chole bhature, dosa variations, or regional dishes. In those cases, the model may predict the closest available class incorrectly. A better future version should use an Indian-food-specific classifier or a larger vision-language model.

## Features

- Food image upload
- Local pretrained image classification support
- Recipe name prediction
- Ingredients list
- Step-by-step cooking instructions
- Calories and macro estimates
- Vegetarian/non-vegetarian and cuisine filters
- High-protein, budget-friendly, and 15-minute recipe filters
- Recipe difficulty score
- Allergy warnings
- Voice-based cooking assistant script
- Leftover-style recipe guidance
- Save favorite recipes
- Shopping list generator
- Correction mode for wrong predictions

## Tech Stack

- Python backend using the standard library HTTP server
- HTML, CSS, and JavaScript frontend
- OpenVINO/Numpy/Pillow for optional local image classification

## Run Locally

Install dependencies:

```powershell
pip install -r requirements.txt
```

Start the app:

```powershell
python app\server.py
```

Open:

```text
http://127.0.0.1:8000
```

## Model Files

Large model files are not included in GitHub upload by default.

Expected local model paths:

```text
app/models/openvino_model.xml
app/models/openvino_model.bin
app/models/config.json
app/models/preprocessor_config.json
```

The app can still run without model files, but image recognition will fall back to saved corrections and text clues.

## Project Structure

```text
app/
  server.py
  vision_model.py
  static/
    index.html
    styles.css
    app.js
  models/
    README.md
requirements.txt
README.md
.gitignore
```

## Future Improvements

- Replace Food-101 model with an Indian-food-specific classifier
- Add a larger recipe knowledge base
- Add confidence-based user confirmation
- Add better nutrition estimation
- Add cloud vision support as an optional mode
