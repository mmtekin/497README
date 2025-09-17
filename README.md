<!-- Banner/Logo -->
<p align="center">
  <img src="logo_match_predictor.png" alt="Match Predictor Logo" width="300"/>
</p>

<h1 align="center">Tennis Match Predictor</h1>

<p align="center">
  <a href="https://github.com/mmtekin/tennisMatchPredictor"><img src="https://img.shields.io/badge/python-3.10%2B-blue.svg" alt="Python Version"/></a>
</p>

---

## Table of Contents
- [About](#about)
- [Features](#features)
- [Architecture](#architecture)
- [Quickstart](#quickstart)
- [Usage](#usage)
- [FAQ](#faq)
- [Contributing](#contributing)
- [Acknowledgements](#acknowledgements)

---

## About
**Tennis Match Predictor** is a Python tool that uses historical ATP match data and a Random Forest classifier to predict match outcomes.  

Target users:
- Data science learners  
- Tennis fans curious about stats-driven predictions  
- Researchers in sports analytics  

---

## Features
- Predicts match outcomes between two players  
- Considers court surface (Hard, Clay, Grass)  
- Uses Random Forest trained on ATP match data  
- Simple CLI for input and output  

---

## Architecture
![System flow from ATP CSV to CLI prediction](architectureDiagram.png)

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

Demo:
![Terminal walkthrough](install_and_run.gif)

---

## Usage
Enter player names and court type:

Demo:
![Prediction demo](prediction_demo.gif)

---

## FAQ

**Which players are supported?**  
Any player present in the ATP dataset (2000–2024).  

**How accurate is it?**  
~88.7% on held-out test data.  

**Can I use a different dataset?**  
Yes. Update the `url` in `tennisPredictor.py` to point to a different CSV with the same columns.

**Does it support WTA matches?**  
No, only ATP data is currently included but you could point it to a different dataset and it will work as long as the columns are the same.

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
