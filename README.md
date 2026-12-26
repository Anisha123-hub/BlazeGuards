# BlazeGuards | Wildfire Monitoring

![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white) ![Streamlit](https://img.shields.io/badge/Streamlit-FF4B4B?logo=streamlit&logoColor=white) ![MySQL](https://img.shields.io/badge/MySQL-4479A1?logo=mysql&logoColor=white)

A collaborative web application for community-based wildfire management, integrating NASA satellite-derived active fire data, computer vision, community participation and historical analysis.

## Features

- Satellite-derived active fire monitoring
- Computer vision-based fire detection
- Community participation and historical analysis
- User and administrator interfaces


## Getting Started

To run BlazeGuards on your local device, follow these steps:

1. Clone this repository to your local device:
   ```
   git clone https://github.com/NiShApOkHaReL/BlazeGuards.git
   ```

2. Create a MySQL database named "blazeguards" using XAMPP or a similar tool, and import the provided database.

3. Install the required Python libraries listed in requirements.txt:

   ```
   pip install -r requirements.txt
   ```

4. To run the user home page, execute the following command:

   ```
   streamlit run app.py
   ```

5. To access the admin page, execute the following command:

   ```
   streamlit run admin.py
   ```

Use the appropriate credentials for the admin login, which can be found in the database in the admin table.

<hr>
Team Members:-
BlazeGuards was developed by a team of five dedicated members:
- Abhinash Bhagat
- Anisha Paudel
- Garima Paudel
- Nisha Pokharel
- Sagar Poudel



