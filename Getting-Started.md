## Contents
1. [Installation](#Installation)
2. [Scraping](#Scraping)

### Prerequisites
Before you begin, ensure you have the following installed:
- Python 3.8 or higher
- pip (Python package installer)
- PostgreSQL 16

### Installation
1. **Clone the Repository**
  ```bash
  git clone https://github.com/m1nce/prize-harvest.git
  ```

2. **Navigate to the Project Directory**
 ```bash
 cd prize-harvest
 ```

3. **Install necessary Python Packages** \
Install into any python/conda environment of your choosing. 
 ```bash
 pip install -r /path/to/requirements.txt
 ```

4. **Install chromedriver (Chrome browser driver)**<br>
Install the necessary driver from [here](https://googlechromelabs.github.io/chrome-for-testing/).<br>
Then, unzip the download and open the file. Move the chromedriver to `usr/local/bin`.

## Scraping
### .env
1. **Create .env file**
In the home directory, create a file called `.env` and follow this structure in the file:
  ```.env
  API_KEY=<YOUR API KEY>
  DB_USER=postgres
  DB_PASS=postgres
  DB_HOST=localhost
  DB_PORT=5432
  ```
Since `.env` is specified in the `.gitignore` file, there will likely be no issues security-wise.<br>
API Key used from https://app.balldontlie.io/
### Database
1. Create the database
 ```bash
 cd db_manager
 python3 create_db.py
 ```

2. Scrape data from API
 ```bash
 cd box_score
 chmod +x run_box_scores.sh
 ./run_script.sh -s first_season -e last_season -w num_workers
 ```
 * `-s first_season`: First season to scrape (example: `2023`).
 * `-e last_season`: Last season to scrape (example: `2023`).
 * `-w num_workers`: Number of workers to use in parallel processing (example: `4`).

Example script:
  ```bash
 cd box_score
 chmod +x run_box_scores.sh
 ./run_script.sh -s 2023 -e 2023 -w 4
 ```
This script will scrape all the data from the 2023 season (2023-2024).

### PrizePicks projections
Assuming home directory:
 ```bash
 python3 prizepicks_scrape.py
 ```