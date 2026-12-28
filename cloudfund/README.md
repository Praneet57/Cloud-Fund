# CloudFund · Django configuration

This package connects the project settings to the bidding application. For installation and a sample auction, follow the [project guide](../README.md).

## Follow a request

1. [urls.py](urls.py) directs the admin path to Django admin and includes the [fund routes](../fund/urls.py) at the site root.
2. [fund/views.py](../fund/views.py) handles registration, opening a round, accepting bids and closing the round.
3. [fund/models.py](../fund/models.py) links bids to participants and rounds. Closing a round records the highest bidder as the winner and marks that participant inactive.

## Local development

Review [settings.py](settings.py) for installed applications, allowed hosts and SQLite configuration. Run management commands from the repository root, where [manage.py](../manage.py) lives.

```sh
python manage.py check
python manage.py showmigrations
```
