# dataBricks_test1

This repository is a simple starter project for testing a connection to Databricks data.

## Setup

1. Copy the sample environment file:
   - cp .env.example .env
2. Update the values in .env with your Databricks workspace host, SQL warehouse HTTP path, and personal access token.
3. Install the Python dependencies:
   - pip install -r requirements.txt
4. Run the connection test:
   - python connect.py

The script sends a simple SQL query to your Databricks warehouse and prints the result if the connection succeeds.

Add Data