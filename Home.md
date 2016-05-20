# Community Event Hub Overview
Experiments in new innovative ways of visualizing community events by integrating social media sites and sentiment analysis with online event publication sites and geocoding.

![Community Event Hub Flow Diagram](http://codefortallahassee.org/gallery/eventhub_flow_diagram.png)

# Project Outline
* Use functional-style programming and build each component as a stand-alone component, so that they are suitable for piping.  Will use [PyToolz](http://toolz.readthedocs.io/) _pipe_ function to wire them together. 
* Build a command-line interface parameter for each component using [Click](http://click.pocoo.org/).
* Use [Pytest](http://pytest.org/) for unit tests.
* Use [Django](https://www.djangoproject.com/) for a front-end.
* Use [Celery](http://www.celeryproject.org/) for asynchronous processing of components in the workflow.
* For the initial releases pull the API keys from environment variables so that they don't accidently end up in the repository.

# Components

## Get Events
**Input**: user entered with the following defaults

    {
      "location": "Tallahassee, FL",
      "date": "This Week",
      "within": 50,
      "units": "mi"
    }
    # date can be: "Today", "This Week", "Next week"
    # or months by name, e.g. "October"
    # or date ranges can be specified the form 'YYYYMMDD00-YYYYMMDD00'

**Output**: tuple of events generator

    (
      {
        "event_title": "",
        "start_time": "",
        "latitude": ""
        "longitude": ""
      }, ...
    )

* **CLI Params**: (-l, --location), (-w, --within), (-d, --date)
* **Modules**: [Eventful API](https://api.eventful.com/libs/python/)
* **Snippets**: [get-events.py](https://gist.github.com/bpeterso2000/940b11d8fa64a48c3bd1a7548de956b3)

## Get Tweets
* **Input**: q ([query](https://dev.twitter.com/rest/reference/get/search/tweets))
* **Output**: (tweet, ...) tuple of tweets generator
* **CLI Params**: (-t, --tweets)
* **Modules**: [Twython](https://twython.readthedocs.io)
* **Snippet**: [get-tweets.py](https://gist.github.com/bpeterso2000/e139a142aed676ec69c6b7d1a1f84142)
* **Notes**: May require paging to retrieve more than 100 tweets



 