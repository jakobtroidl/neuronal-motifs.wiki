## For Developer 
### Installation

Requirements: 
* [`Node.js`](https://nodejs.org/en/)
* [`conda`](https://conda.io/projects/conda/en/latest/user-guide/install/index.html)

Clone the repository:
```bash
git clone https://github.com/jakobtroidl/neuronal-motifs.git && cd neuronal-motifs
```

Install/activate the conda environmeny and start the backend:
```bash
cd neuronal_motifs/server/
conda env create -f environment.yml && conda activate neuronal-motifs
python main.py
```

From the root directory of the repository, install frontend dependencies and start the frontend:
```bash
cd neuronal_motifs/client/
npm install
npm run start
```

The application is accessible under http://localhost:3000/

### Development
- In PyCharm make sure the client and source directory are set as the source root (right click directory > mark directory as > source root)

### Download Cache
Instead of downloading the neurons from data server (https://neuprint.janelia.org/) each time, we will store the date to a local folder and load the data from the folder.
- [Click here](https://drive.google.com/file/d/1HKMRcnVgAtyc9pIsJ3gIyj4-fs0hfVcL/view?usp=share_link) to download the cache 
- Unzip to `neunonal_motifs/server/cache/data/neurons/`

## For both Developer and Scientist
### Set Auth Token
Please add your personal neuPrint authentication token under `Settings > Auth Token`. You can find your token [here](https://neuprint.janelia.org/account). 

## Interface
![interface](https://user-images.githubusercontent.com/3071179/203495080-769675cc-1482-4142-8414-9e7e506ab7d5.png)

Nemo’s interface consists of three panels and space between the panels for the 3d rendering viewer. Sketch panel is on the left side, graph summary panel is on the right top corner, and abstraction slider panel is on the right bottom. The sketch panel allows searching for a motif instance by drawing a sketch of a motif. Once the motif instance is selected from the search result, 3d rendering displays in the viewer. The graph summary panel displays the overview of 3d renderings with a simple node-edge graph. The abstraction slider panel enables simplifying high-resolution 3d rendering into the motif sketch.