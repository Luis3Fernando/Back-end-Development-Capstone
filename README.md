# Back-End Development Capstone: Band Website

Django website for the band, with songs, photos, concerts and user accounts.

## Environment Setup

1. Create the repository from the template with **Use this template** (not Fork), name it **Back-end-Development-Capstone** and make it **Public**:
   https://github.com/ibm-developer-skills-network/sfvih-Back-end-Development-Capstone

2. Clone the repository and run `bin/setup.sh`:

        git clone https://github.com/Luis3Fernando/Back-end-Development-Capstone.git
        cd Back-end-Development-Capstone
        bash ./bin/setup.sh

   A successful run ends with `Capstone Environment Setup Complete`. It creates the virtual environment in `~/venv`.

3. Open a new terminal and check the version with `python --version`. Python 3.9.x is required.

## Run

        python manage.py migrate
        python manage.py runserver

## Pages

- Home, /songs/, /photos/ and /concert/
- /signup/, /login/, /logout/ and /admin/
