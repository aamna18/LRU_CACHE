LRU Cache with GUI and Database Integration
Overview
This project implements a Least Recently Used (LRU) Cache with an interactive GUI for enhanced usability. The LRU Cache ensures efficient management of data by evicting the least recently accessed item when the cache reaches its maximum capacity. Key features include real-time cache management, integration with an SQLite database for persistence, and detailed performance tracking.

Features
Efficient Data Structure:
Built using a doubly linked list and a dictionary to achieve constant time complexity, O(1), for both get and put operations.
GUI Interface:
Displays the cache's state, allows user input, and provides options to save or reset the cache.
Database Integration:
Cache state is stored in cache.db for persistence across sessions.
A query (view_db.sql) is included to display the current cache using SQLite.

Performance Tracking:
Tracks hits, misses, access count, hit rate, and miss rate to evaluate efficiency.
Instructions

Setup:
Ensure all project files (project_file.py, cache.db, and view_db.sql) are in the same directory.
Install Python dependencies as needed.

Running the Project:
Execute the main script (project_file.py) to launch the GUI.

Database Interaction:
cache.db: Stores the current cache state.
view_db.sql: Use this file with any SQLite client to display the current cache. Add .sql extension if required by your database viewer.

Cache Operations:
Put: Add or update a key-value pair in the cache.
Get: Retrieve a value by its key.
Reset: Clear the cache and database for a fresh start.
The GUI provides a detailed performance summary, including cache hit/miss rates and total access counts.

File Descriptions
project_file.py: This file contains the main code for the project. It includes the implementation of the LRU Cache, the graphical user interface (GUI), and functions for interacting with the cache and database.

cache.db: This is the SQLite database file where the cache data is saved. It ensures that the cache's state is stored persistently, even if the application is closed.

view_db.sql: This is a script file containing an SQL query. You can use it to view the contents of the cache.db file in an SQLite database viewer. If required, you can rename the file with a .sql extension to make it compatible with database tools.

