When upgrading your instance for the new implementation of FieldChoices that includes ModelTranslation, you have to do it in two steps:

***First back up everything!***

### Step 1
1. Checkout the waypoint: `git checkout 014ba6d67782d629a2cf5fe3c1f4a7f5bc9e99c6`
2. Install the requirements: `pip install -r requirements.txt`
3. Migrate: `bin/develop.py migrate` 

### Step 2  
1. Checkout the waypoint: `git checkout b2a7158739818bb0e8e95ad93d24f307c3c0b18b`
2. Install the requirements: `pip install -r requirements.txt`
3. Migrate: `bin/develop.py migrate` 