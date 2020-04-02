## Fill out the FFR
The FFR, or [SF-425](https://www.gsa.gov/forms-library/federal-financial-report), is a form grantees have to fill out and submit at least four times per year. 

To reduce duplicative, error prone data entry this tool fills out more than a quarter of the FFR's fields using data from SAM.gov, where all grant applicants must register before applying for grants. 

The project code is available [here](https://github.com/18F/federal-grant-reporting/tree/master/sam-to-ffr).

![prepopulating the SF-425 file](https://github.com/18F/federal-grant-reporting/blob/master/sam-to-ffr/SAMtoFFR.gif)

## How to run this application
This is a Flask app. To run:

> FLASK_APP=app.py flask run

If `which pdftk` returns anything other than `/usr/bin/pdftk`, you'll need to first set the PDFTK_PATH env variable:

> EXPORT PDFTK_PATH='what/was/returned'
