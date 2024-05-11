# PLEASE FOLLOW THE STEPS BELOW IN ORDER.

## 0. Requirements
This program was developed on Python 3.11. Therefore, having Python version 3.11 or newer installed on your computer is recommended. The program itself uses about 200 MB of RAM when running.

## 1. Preparation
1. Clone this repository, or download it as a zip file and extract it. The dataset is already included in the `./data` directory.
    ```
    git clone https://github.com/Jangsoodlor/uk-flight.git
    ```
2. Navigate to the project's directory
    ```
    cd uk-flight
    ```

## 2. Setting up a virtual environment (optional, recommended)
If you haven't changed your working directory to `uk-flight` yet, please do so by `cd uk-flight`.
1. Creates a Virtual Environment
   ```
   python -m venv env
   ```
   You could replace `env` with any name you prefer.

2. Activate the virtual environment<br>
   On Windows:
   ```
   .\env\Scripts\activate
   ```
   On UNIX-based operating systems (MacOS, Linux, etc.):
   ```
   .env/bin/activate
   ```
   If you replace `env` with another name, use that name instead of env. For example, if you use `dog` as your virtual environment name, you should run `.\dog\Scripts\activate` or `.dog/bin/activate` accordingly.<br>
   More information regarding virtual environment activation can be found [here](https://docs.python.org/3/library/venv.html#how-venvs-work)

## 3. Installing dependencies
If you haven't changed your working directory to `uk-flight` yet, please do so by `cd uk-flight`.<br>
You must install all the required dependencies by running the following command for the program to work.
```
pip install -r requirements.txt
```

## 4. Run the program
```
python main.py
```