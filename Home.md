A [template repository](https://docs.github.com/en/repositories/creating-and-managing-repositories/creating-a-repository-from-a-template) with all the fundamentals needed to develop and deploy a Python data-processing routine for [Prefect](prefect.io) pipelines.

It contains:

* 🌊 A `flow.py` file with an example function that’s ready to run
* 🚧 A local development configuration that can run independently
* ☁️ A cloud production configuration for a Google Kubernetes Engine executor with Docker storage
* 📈 Easy vertical scaling of production workers via Dask
* 🧪 Unit tests via pytest
* 🚢 Automated deployment via GitHub releases and actions

This wiki contains documentation explaining how to configure and run the code. The repository does not include the necessary configuration of a [Prefect Agent](https://docs.prefect.io/orchestration/agents/overview.html) to orchestrate flow runs. You can learn how to do that in our post, ["How to deploy a Prefect agent to Google Kubernetes Engine"](https://gist.github.com/palewire/072513a9940478370697323c0d15c6ec)

## Table of contents

* [Getting Started](https://github.com/biglocalnews/prefect-flow-template/wiki/1.-Getting-Started)
* [Google Cloud Deployment Configuration](https://github.com/biglocalnews/prefect-flow-template/wiki/2.-Google-Cloud-Deployment-Configuration)
* [Releasing updates](https://github.com/biglocalnews/prefect-flow-template/wiki/3.-Releasing-updates)

## About

The project is sponsored by [Big Local News](https://biglocalnews.org/#/about), a program at Stanford University that collects data for impactful journalism. The code is maintained by [Ben Welsh](https://palewi.re/who-is-ben-welsh/), a visiting data journalist from the Los Angeles Times.