# 🚲 NYC Citi Bike Project

**ORIE 5530 · Modeling Under Uncertainty** (Cornell Tech, Fall 2026)

Analysis of NYC Citi Bike trip data for August 2026: data cleaning and warm-up questions, Markov chain models of three stations (Part I), and a simulation of bike availability (Part II). The main file is `Modeling Under Uncertainty Project.ipynb`.

## Setup

1. **Get the project folder** in either of two ways:
   - **Gradescope:** download and open the folder we submitted, or
   - **GitHub:** clone the repo:
     ```bash
     git clone https://github.com/ethanw2701/citibike-project.git
     ```
2. **Add the data if it is missing.** The trip data is not in the GitHub repo because of its size (about 1 GB). If your copy has no `202608-citibike-tripdata/` folder, download [202608-citibike-tripdata.zip](https://s3.amazonaws.com/tripdata/202608-citibike-tripdata.zip) and unzip it. Put the six CSV files in a folder with that exact name, next to the notebook.
3. **Check the folder structure:**
   ```
   project folder/
   ├── Modeling Under Uncertainty Project.ipynb   (main notebook)
   ├── README.md
   └── 202608-citibike-tripdata/
       ├── 202608-citibike-tripdata_1.csv
       ├── 202608-citibike-tripdata_2.csv
       ├── 202608-citibike-tripdata_3.csv
       ├── 202608-citibike-tripdata_4.csv
       ├── 202608-citibike-tripdata_5.csv
       └── 202608-citibike-tripdata_6.csv
   ```
4. **Install the required software** (see Requirements below).
5. **Open `Modeling Under Uncertainty Project.ipynb` and Run All.**

## Requirements

Python 3 with `pandas`, `numpy`, `matplotlib`, `seaborn`, `jinja2` (for the styled tables), and Jupyter:

```bash
pip install pandas numpy matplotlib seaborn jinja2 notebook
```

## Settings

- **Data:** the six CSV files in the archive. The warm-up uses all of August 2026; Parts I and II use weekdays only (21 days).
- **Stations:** 7 Ave & Central Park South (70 docks), 55 Ave & Center Blvd (24 docks), Roosevelt Island Tramway (36 docks). Dock counts are from Google Maps.
- **Time blocks:** 7-10am and 4-7pm, in 10-minute steps (18 per block).
- **Simulation:** 1,000 runs, starting at half capacity (rounded down) unless stated otherwise.
- **Random seed:** 42, reset on each call to `simulate`.

Running all cells in order reproduces every figure and table in the notebook.
