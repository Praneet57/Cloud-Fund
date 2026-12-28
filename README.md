# CloudFund

A Django simulation of a chit fund auction. Each round collects bids from active participants. When the round closes, the highest bidder wins and leaves the pool for subsequent rounds.

## Run locally

With Python 3.10 or newer and an active virtual environment, run the following commands.

```sh
git clone https://github.com/Praneet57/Cloud-Fund.git
cd Cloud-Fund
python -m pip install -r requirements.txt
python manage.py makemigrations fund
python manage.py migrate
python manage.py runserver
```

Open the [dashboard](http://127.0.0.1:8000/). To use Django admin, run `python manage.py createsuperuser`.

## Try a round

1. Register three fictional participants through **Join Fund**. Use distinct sample wallet addresses.
2. Select **Start New Round** on the dashboard and submit different bids from the bidding page.
3. Select **End Round**. Check the winner in the round history and confirm that only the other two participants are active for the next round.

## Data model

The [models](fund/models.py) link each bid to a participant and a bidding round. A round stores its winner, and the participant’s active flag controls eligibility. The [views](fund/views.py) implement the selection and update both records.

## Routes

| Path | Purpose |
| --- | --- |
| `/` | Dashboard and round history |
| `/join/` | Register a participant |
| `/participants/` | View participants |
| `/bidding/` | Submit a bid |
| `/start-round/` | Start the next round |
| `/end-round/` | Select the highest bidder and close the round |
| `/admin/` | Django admin |
