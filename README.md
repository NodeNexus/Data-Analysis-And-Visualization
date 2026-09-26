# Data analysis practicals

Eight practicals about getting data in, cleaning it, asking it questions and drawing the answers.

**[Project page](https://nodenexus.github.io/Data-Analysis-And-Visualization/)**

[![Data analysis practicals, shown in its browser demo](https://nodenexus.github.io/Data-Analysis-And-Visualization/preview.png)](https://nodenexus.github.io/Data-Analysis-And-Visualization/)

## What it does

- Loads data from text, CSV, JSON, XML and Excel files, a web service and a database.
- Cleans what is missing, doubled or in the wrong form.
- Finds patterns: correlation, regression, trend and season, and a forecast with ARIMA.
- Draws them with Matplotlib, Seaborn, Plotly and Excel.

## Run it

1. Get the code:
   ```bash
   git clone https://github.com/NodeNexus/Data-Analysis-And-Visualization.git
   cd Data-Analysis-And-Visualization
   pip install -r requirements.txt
   jupyter lab
   ```
2. Open a notebook and run it from top to bottom.
3. PRAC4 needs a free key from [OpenWeatherMap](https://openweathermap.org/api). Put it in the environment variable `OPENWEATHER_API_KEY` or in a file `PRAC4/apikey.txt`. Git ignores that file.

## The practicals

| Folder | Topic |
|---|---|
| [LAB1](https://github.com/NodeNexus/Data-Analysis-And-Visualization/tree/main/LAB1), [PRAC1](https://github.com/NodeNexus/Data-Analysis-And-Visualization/tree/main/PRAC1) | Python basics, then loading and cleaning TXT, CSV, JSON and XML |
| [PRAC2](https://github.com/NodeNexus/Data-Analysis-And-Visualization/tree/main/PRAC2) | Exploring the sales of a superstore in Excel |
| [PRAC3](https://github.com/NodeNexus/Data-Analysis-And-Visualization/tree/main/PRAC3) | Changing, grouping and joining tables, correlation and regression |
| [PRAC4](https://github.com/NodeNexus/Data-Analysis-And-Visualization/tree/main/PRAC4) | Current and past weather from the OpenWeatherMap service |
| [PRAC5](https://github.com/NodeNexus/Data-Analysis-And-Visualization/tree/main/PRAC5) | From Excel into a database and back, with SQLite and SQLAlchemy |
| [PRAC6](https://github.com/NodeNexus/Data-Analysis-And-Visualization/tree/main/PRAC6) | Time series: trend, season, smoothing and an ARIMA forecast |
| [PRAC7](https://github.com/NodeNexus/Data-Analysis-And-Visualization/tree/main/PRAC7) | Line and scatter plots: does advertising sell? Correlation 0.9988 |
| [PRAC8](https://github.com/NodeNexus/Data-Analysis-And-Visualization/tree/main/PRAC8) | Histograms, box, bar and pie charts, in Python and in Excel |

## Tested

Every notebook except PRAC4 was run from top to bottom in December 2026 with Python 3.12. PRAC4 needs a key and shows its saved results.

## Good to know

- The names of people in the student data are invented.
- The sales figures in PRAC7 are a small made-up table. That is why advertising and sales fit together so well.

## Licence

[MIT](LICENSE)
