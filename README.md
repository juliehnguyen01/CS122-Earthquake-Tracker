
# CS 122 Final Project — Global Earthquake Tracker & Analyzer

## Authors

- Julie Nguyen — Author #1 (Home Page, Data Collection and Storage)
- Vishal Kumar — Author #2 (Analysis Page, Data Analysis and Visualization)

## Project Description

For this project assignment, we developed a Global Earthquake Tracker and Analyzer using Python. This program enables users to explore earthquake activity around the world. Users have the ability to select different locations, specific date ranges, and earthquake magnitudes to retrieve information from the internet.

The program additionally analyzes the collected data and showcases earthquake patterns through visualizations such as graphs and statistical calculations. Our end goal is to provide a simple yet interactive application to help users better understand earthquake activity worldwide.

## Project Components

### 1. User Interface

- Developed a graphical user interface (GUI) using Python's Tkinter library.
- Created two separate windows: a home page and an analysis page.
- Implemented buttons, dropdown menus, and text input fields.
- Allows users to filter earthquake data by region, date, and magnitude.
- Provides earthquake statistics and visualizations based on retrieved data.
- Implemented input validation and error handling.

### 2. Data Collection and Storage (Author #1 - Julie Nguyen)

- Integrated the USGS Earthquake API to retrieve real-world earthquake data.
- Used Python's Requests library to send API requests.
- Implemented geographical filtering using latitude and longitude boundaries.
- Retrieves up to 100 earthquake records per search.
- Collects six attributes: date, location, magnitude, depth, latitude, and longitude.
- Used Python's CSV library to organize and store earthquake data.
- Automatically updates the CSV file after each successful search.

Data Source: https://earthquake.usgs.gov/fdsnws/event/1/

### 3. Data Analysis and Visualization (Author #2 - Vishal Kumar)

- Used Python's Pandas library to read and analyze earthquake CSV data.
- Used NumPy to perform numerical and statistical calculations.
- Calculates the total number of earthquakes, average magnitude, maximum magnitude, and average depth.
- Created graphs using Matplotlib to visualize earthquake activity and magnitude distributions.
- Displays calculated statistics and visualizations on the application's analysis page.

## Technologies Used

- Python
- Tkinter
- Requests
- CSV
- Pandas
- NumPy
- Matplotlib
- USGS Earthquake API
- Git and GitHub

## Installation Instructions

### Prerequisites

- Git
- Anaconda or Miniconda

### Step 1: Clone the repository

```bash
git clone https://github.com/juliehnguyen01/CS122-Earthquake-Tracker.git
```

### Step 2: Navigate to the project folder

```bash
cd CS122-Earthquake-Tracker
```

### Step 3: Create a Conda environment

```bash
conda create -n earthquake_tracker python=3.13
```

### Step 4: Activate the environment

```bash
conda activate earthquake_tracker
```

### Step 5: Install the required libraries

```bash
pip install -r requirements.txt
```

If Tkinter is unavailable, run:

```bash
conda install tk
```

### Step 6: Run the application

```bash
python main.py
```

## How to Use the Application

1. Launch the application.
2. Enter a minimum earthquake magnitude between 0 and 10.
3. Enter a start date and end date using the YYYY-MM-DD format.
4. Select a geographical region from the dropdown menu.
5. Click "Search Earthquakes" to retrieve earthquake data.
6. Click "OK" after receiving the successful search notification.
7. Click "View Earthquake Analysis" to view statistics and visualizations.
8. Click "Reset Filters" to restore the default search settings.
