# lab2

A short Python notebook for connecting to Azure Synapse, querying climate data (temperature and precipitation), and generating visual analysis.

Overview

This notebook performs end-to-end climate data analysis using an Azure Synapse SQL database. It retrieves yearly temperature and precipitation values, visualizes trends, and computes changes between years. A specific weather station can also be selected for more detailed, local analysis.

Features

Connects to Azure Synapse using pyodbc and SQLAlchemy

Loads processed climate tables (temperature, precipitation, parquet data)

Aggregates data by year

Visualizes:

Average yearly temperature

Total yearly precipitation

Computes year-over-year climate differences

Allows selecting a specific station for focused analysis

Requirements

The notebook installs the required packages automatically, including:

pandas

matplotlib

sqlalchemy

pyodbc

How It Works

Install required libraries

Connect to Azure Synapse SQL

Execute SQL queries to retrieve climate metrics

Load results into Pandas DataFrames

Plot trends for temperature and precipitation

Calculate year-over-year differences

Optionally filter results by station/town

Output

The notebook produces:

Graphs of yearly temperature and precipitation

Tables of yearly differences

Local climate analysis for a selected station
