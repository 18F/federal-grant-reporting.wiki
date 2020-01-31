## Fill out the FFR
The FFR, or [SF-425](https://www.gsa.gov/forms-library/federal-financial-report), is a form grantees have to fill out and submit at least four times per year. This proof-of-concept demo fills out several of the FFR's fields using data from SAM.gov, where all grant applicants must register before applying for grants.

## How we got here
We began by researching the broader federal grant reporting landscape.
* Where does everyone experience duplication? 
* What systems do all grantees have to interact with? 
In an open data model, grantees could enter data just once, and grant managers and auditors could pull the data they want when they want it.

The team created a proof of concept that uses data from the SAM API to pre-populate more than a quarter of the fields in the  SF-425, based off information provided when applying for a grant, reducing error prone and duplicative data entry. 

## How to run this application
This is a Flask app. To run:

> FLASK_APP=app.py flask run

If `which pdftk` returns anything other than `/usr/bin/pdftk`, you'll need to first set the PDFTK_PATH env variable:

> EXPORT PDFTK_PATH='what/was/returned'
