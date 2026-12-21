# A CSV to PDF Converter

If you're reading this, I bet you're a very cool person B)

## Running The Program (in Linux)

### 1. Clone the repository in the terminal command line to your desired directory

For notes on installing git: https://git-scm.com/install/linux

```
git clone https://github.com/joel-villa/CSV_To_PDF.git
```

### 2. Install python if necessary 

See: https://docs.python-guide.org/starting/install3/linux/

### 3. Create a virtual python environment inside the CSV_to_PDF folder 

this is where all installed python resources will live

```
cd CSV_to_PDF
python -m venv venv
```

If that doesn't work try...

```
python3 -m venv venv
```

### 4. Load the virtual environment you just created

```
source venv/bin/activate
```

### 5. Load the requirements necessary for the project

```
pip install -r requirements.txt
```

### 6. Run the program!

```
python -m src.main
```

- You should be prompted to paste the path to your .csv file and to create settings 
- A pdf file of the same name as the csv will be created in the same directory that the .csv file lives!
- Hope this helps!

## If it's Already Installed do this

(1) Change to correct directory

```
cd <path>/<to>/<directory>
```

(2) Activate the virtual environment

```
source venv/bin/activate.fish
```

OR 

```
source venv/bin/activate.fish
```

(3) Run It

```
python -m src.main
```
