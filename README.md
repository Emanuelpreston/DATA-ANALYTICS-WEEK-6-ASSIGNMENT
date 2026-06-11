# DATA-ANALYTICS-WEEK-6-ASSIGNMENT

# Custom Social Network Analysis & Visualisation

## Project Overview
This project maps a clean, custom-built social network of 12 nodes and 22 edges representing personal real-life interactions across distinct social circles (Core, University, High School, and Family). The pipeline handles loading data with Pandas, computing mathematical graph metrics with NetworkX, and rendering an interactive HTML5 force-directed graph via PyVis.

### Insight Communicated
The network exposes high clustering within specific groups, showing that while my friends interact heavily amongst themselves, **Friend_E** and **Me** act as the unique structural bottlenecks bridging distinct social circles.

 https://emanuelpreston.github.io/DATA-ANALYTICS-WEEK-6-ASSIGNMENT/network.html 

## Data Schema & Attributes
- **Nodes (`nodes.csv`)**: Represent anonymised individuals.
  - `group`: Categorical classification (Core, University, High School, Family).
- **Edges (`edges.csv`)**: Represent messaging connection channels.
  - `weight`: Numerical value signifying message volumes per week.

## Visual Encodings
1. **Node Size**: Scaled dynamically by Degree Centrality (larger = more connections).
2. **Node Colour**: Multi-coloured categorical grouping to isolate separate friend groups.
3. **Edge Thickness**: Visualizes interaction weight (thicker lines denote higher weekly messaging volume).

## How to Run Locally
1. Clone this repository.
2. Install dependencies:
   ```bash

    pip install pandas networkx pyvis

   Run the main script:
  main.ipynb

  Open the generated network.html file in any web browser to interact with the network graph.

  
