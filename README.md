<!-- Banner/Logo -->
<p align="center">
  <img src="logo_match_predictor.png" alt="Tennis Match Predictor logo featuring a tennis ball and racket with the project name" width="300"/>
</p>

<h1 align="center">Tennis Match Predictor</h1>

<p align="center">
  <a href="https://github.com/mmtekin/tennisMatchPredictor"><img src="https://img.shields.io/badge/python-3.10%2B-blue.svg" alt="Python Version"/></a>
</p>

<p align="center">
  <strong>A Python tool that uses historical ATP match data and a Random Forest classifier to predict tennis match outcomes.</strong>
</p>

---

## Table of Contents
- [Features](#features)
- [Architecture](#architecture)
- [Quickstart](#quickstart)
- [Usage](#usage)
- [FAQ](#faq)
- [Contributing](#contributing)
- [Acknowledgements](#acknowledgements)  

---

## Features

### Match Outcome Prediction
Predicts the winner of a match between any two ATP players using machine learning. The model analyzes historical performance data to generate predictions based on player matchups.

### Surface-Specific Analysis
Court surface significantly impacts match outcomes. The predictor considers three main surface types:
- **Hard Court** - Most common surface, moderate speed
- **Clay Court** - Slower surface, favors baseline and heavy spin players
- **Grass Court** - Fastest surface, favors aggressive and serve-and-volley players

Each player's performance varies by surface, and the model accounts for this in its predictions.

### Random Forest Classification
The prediction engine uses a Random Forest classifier trained on over two decades of ATP match data (2000-2024). This ensemble learning method combines multiple decision trees for accurate predictions, handles complex player statistics and matchup dynamics, and achieves ~88.7% accuracy on test data.

### Comprehensive Historical Data
The model learns from extensive ATP match history including head-to-head records between players, surface-specific win rates, career statistics and rankings, and recent form and performance trends.

### Simple Command-Line Interface
User-friendly CLI that prompts for player names and court surface, provides instant predictions, and works on all major operating systems (Windows, macOS, Linux). No programming knowledge required to use.  

---

## Architecture

The Tennis Match Predictor follows a straightforward machine learning pipeline:

1. **Data Collection** - ATP match data from 2000-2024 is loaded from CSV format, containing historical match results, player statistics, and surface information

2. **Feature Engineering** - Raw match data is processed to extract relevant features including:
   - Player win rates by surface type
   - Head-to-head records between players
   - Recent performance trends
   - Historical rankings and statistics

3. **Model Training** - A Random Forest classifier learns patterns from the processed features, building an ensemble of decision trees that can predict match outcomes based on player matchups and surface type

4. **Prediction Interface** - Users interact through a simple command-line interface, entering two player names and selecting a court surface (Hard, Clay, or Grass)

5. **Output** - The trained model analyzes the matchup and predicts which player is more likely to win based on historical data patterns

![Architecture diagram showing the data flow: ATP CSV data is loaded, processed through feature engineering, fed into a Random Forest classifier for training, and outputs match predictions via CLI](architectureDiagram.png)

---

## Quickstart

Clone the repository:
```bash
git clone https://github.com/mmtekin/tennisMatchPredictor
cd tennisMatchPredictor
```

Create a virtual environment:
```bash
python3 -m venv venv
source venv/bin/activate   # Linux/macOS
venv\Scripts\activate      # Windows
```

> On Debian/Ubuntu, install venv first if you see an `ensurepip` error:
> ```bash
> sudo apt update && sudo apt install python3-venv -y
> ```

Install dependencies:
```bash
pip install -r requirements.txt
```

Run the predictor:
```bash
python tennisPredictor.py
```

Installation Demo:
![Animated GIF showing terminal commands: cloning the repository, creating a virtual environment, installing dependencies with pip, and running the predictor script](install_and_run.gif)

---

## Usage

### Basic Workflow

Once the predictor is running, follow these steps:

1. **Enter Player 1 Name**  
   Type the first player's full name (e.g., `Novak Djokovic`, `Roger Federer`, `Rafael Nadal`)
   
2. **Enter Player 2 Name**  
   Type the second player's full name
   
3. **Select Court Surface**  
   Choose from:
   - `Hard` - Hard court surface
   - `Clay` - Clay court surface  
   - `Grass` - Grass court surface

4. **View Prediction**  
   The model will display the predicted winner

### Example Predictions

**Example 1: Classic Rivalry on Clay**
```
Enter Player 1 name: Rafael Nadal
Enter Player 2 name: Novak Djokovic
Select court surface (Hard/Clay/Grass): Clay

Prediction: Rafael Nadal is predicted to win
```

**Example 2: Hard Court Match**
```
Enter Player 1 name: Roger Federer
Enter Player 2 name: Carlos Alcaraz
Select court surface (Hard/Clay/Grass): Hard

Prediction: Carlos Alcaraz is predicted to win
```

**Example 3: Grass Court Showdown**
```
Enter Player 1 name: Andy Murray
Enter Player 2 name: Novak Djokovic
Select court surface (Hard/Clay/Grass): Grass

Prediction: Novak Djokovic is predicted to win
```

### Prediction Demo

![Animated GIF demonstrating the prediction workflow: user enters two player names and selects a court surface type, then the model displays the predicted match winner with confidence percentage](prediction_demo.gif)

---

## FAQ

### General Questions

**Which players are supported?**  
Any player present in the ATP dataset (2000–2024). This includes all major ATP tour players from the past two decades.

**How accurate is it?**  
The model achieves approximately 88.7% accuracy on held-out test data. However, accuracy can vary based on player matchups and other factors.

**Can I use a different dataset?**  
Yes. Update the `url` in `tennisPredictor.py` to point to a different CSV with the same columns (player names, surface, match results, etc.).

**Does it support WTA matches?**  
No, only ATP data is currently included. However, you could point it to a WTA dataset with the same column structure and it should work.

**Why do I get different predictions on different surfaces?**  
Player performance varies significantly by surface. For example, clay court specialists may dominate on clay but struggle on grass. The model accounts for these surface-specific tendencies.

### Troubleshooting & Common Errors

**Error: `No module named 'ensurepip'` (Debian/Ubuntu)**  
Solution: Install the Python venv package:
```bash
sudo apt update && sudo apt install python3-venv -y
```

**Error: `ModuleNotFoundError` when running the predictor**  
Solution: Make sure you've activated your virtual environment and installed dependencies:
```bash
source venv/bin/activate  # or venv\Scripts\activate on Windows
pip install -r requirements.txt
```

**Error: `Player not found` when entering a name**  
Solutions:
- Make sure you're using the player's full name (e.g., "Rafael Nadal" not "Nadal")
- Check spelling and try variations (e.g., "Andy Murray" vs "Andrew Murray")
- Verify the player competed in ATP matches between 2000-2024

**Error: Network/download errors when loading data**  
Solutions:
- Check your internet connection
- Verify firewall isn't blocking Python/pip
- Try downloading the CSV manually and updating the file path in the code

**Error: `pip: command not found`**  
Solution: Ensure pip is installed:
```bash
python3 -m ensurepip --upgrade
```

**Error: Python version compatibility issues**  
Solution: This project requires Python 3.10 or higher. Check your version:
```bash
python3 --version
```
If needed, install a newer Python version from [python.org](https://www.python.org/downloads/).

**How can I verify installation was successful?**  
After running `pip install -r requirements.txt`, you can verify by checking installed packages:
```bash
pip list
```
You should see scikit-learn, pandas, numpy, and requests in the list.

---

## Contributing
Fork the repo and open a pull request.  
Bug reports and feature requests → [GitHub Issues](https://github.com/mmtekin/tennisMatchPredictor/issues).  

---

## Acknowledgements
- [Jeff Sackmann’s Tennis Data](https://github.com/JeffSackmann)  
- scikit-learn, pandas, NumPy, requests  

---

<p align="center">
  <sub>Built by M. Malik Tekin</sub>
</p>
