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

## Geocoder
* **Input**: user enters (place, provider=?), defaults to a free geocoder provider without rate limits (not selected yet)
* **Output**: (latitude, longitude)
* **CLI Params**: -p, --place and --g, --geocoder
* **Modules**: [Geocoder](https://geocoder.readthedocs.io/)
* **Snippets**: [Mapbox Places](https://gist.github.com/bpeterso2000/d1bfedb74cf7672ee991)


 