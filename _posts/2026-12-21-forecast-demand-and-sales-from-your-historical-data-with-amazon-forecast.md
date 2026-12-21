---
published: true
layout: post
title: 'Forecast Demand And Sales From Your Historical Data With Amazon Forecast'
image: https://kinlane-images.s3.amazonaws.com/apievangelist/api-evangelist-images/forecast-demand-and-sales-from-your-historical-data-with-amazon-forecast.png
date: 2026-12-21 20:00:00 +0000
author: Kin Lane
tags:
  - Provider Stories
  - Amazon Forecast
  - Artificial Intelligence Management
  - Model Training & Data
  - Forecasting
  - Machine Learning
---

How much stock should you order for next month? How many staff will you need on the busiest days of the season? Most businesses answer these questions with a spreadsheet and a gut feeling. If you already have a history of sales, orders or visits, you can do better. [Amazon Forecast](https://apis.io/providers/amazon-forecast/) turns that history into predictions, and it does so through an API, a way for your own software or an AI assistant to send it data and ask for a forecast without anyone clicking through a console.

## What Amazon Forecast does

Amazon Forecast is a fully managed service from Amazon Web Services that uses machine learning to produce forecasts from time-series data, which just means numbers recorded over time, like daily sales. Amazon says it picks suitable algorithms automatically, so you do not need machine learning expertise to use it. The details are on the [Amazon Forecast product page](https://aws.amazon.com/forecast/).

The process has a few nouns worth defining once. A dataset holds your historical data. A dataset group bundles related datasets. A predictor is the model trained on them. A forecast is what the predictor produces, and you can export it to Amazon S3, AWS's file storage.

## What you can get done

### [Model Training & Data](https://apis.io/capabilities/model-training-data/)

Everything starts with getting your history in. This capability covers creating datasets and loading files into them, then checking that the load worked.

- `POST /#CreateDataset` creates a dataset for time-series forecasting, including how often the data is recorded.
- `POST /#CreateDatasetImportJob` loads your CSV or Parquet files into a dataset.
- `POST /#DescribeDatasetImportJob` tells you whether an import succeeded or failed.
- `POST /#ListDatasetImportJobs` lists your imports, filterable by status.
- `POST /#ListDatasets` lists the datasets you have created.

### [Artificial Intelligence Management](https://apis.io/capabilities/artificial-intelligence-management/)

Once data is in, you train a model and, importantly, understand why it predicts what it does. Explainability shows which factors, such as holidays, drove a forecast, which matters when you have to defend a number to your boss.

- `POST /#CreatePredictor` trains a predictor on a dataset group.
- `POST /#DescribePredictor` shows how a predictor was trained and its status.
- `POST /#ListPredictors` lists your predictors.
- `POST /#CreateExplainability` explains what drove a predictor's forecasts.
- `POST /#DescribeExplainability` checks the details and status of an explanation.

## Workflows that put it together

A workflow is a recipe of several calls in order, which matters here because each step has to finish before the next can start.

- [End to End Pipeline](https://apis.io/arazzos/amazon-forecast/amazon-forecast-end-to-end-pipeline-workflow/) creates a dataset, dataset group, predictor and forecast in one chained pass.
- [Group Then Train](https://apis.io/arazzos/amazon-forecast/amazon-forecast-group-then-train-workflow/) creates a dataset group, waits until it is active, then trains a predictor.
- [Predict and Forecast](https://apis.io/arazzos/amazon-forecast/amazon-forecast-predict-and-forecast-workflow/) trains a predictor and produces a forecast, waiting on each.
- [Generate Forecast](https://apis.io/arazzos/amazon-forecast/amazon-forecast-generate-forecast-workflow/) creates a forecast from an existing predictor and tags it.
- [Export Forecast](https://apis.io/arazzos/amazon-forecast/amazon-forecast-export-forecast-workflow/) creates a forecast and exports it to S3.

## Ask for it in plain language

Our conversational overlays map everyday questions to the right operation, so an assistant knows which call answers which question. These are the kinds of questions the [datasets phrasing overlay](https://apis.io/overlays/amazon-forecast/amazon-forecast-datasets-api-phrasing-overlay/) and its siblings cover:

- How do I load my CSV or Parquet training data into a Forecast dataset?
- Did my dataset import job succeed or fail?
- How do I create a dataset for time-series forecasting?
- How do I explain why a forecast turned out the way it did?
- Can I see the impact of holidays on a forecast?

## Getting started

Amazon Forecast is listed as freemium with self-serve signup through an AWS account, and it is a hosted service you call. Billing is usage-based; for example, imported data is listed at $0.088 per GB. The full breakdown is in the [Amazon Forecast pricing section on APIs.io](https://apis.io/providers/amazon-forecast/#pricing) and on [AWS's own pricing page](https://aws.amazon.com/forecast/pricing/). Read [What is Amazon Forecast](https://docs.aws.amazon.com/forecast/latest/dg/what-is-forecast.html) first, then browse the [Amazon Forecast profile on APIs.io](https://apis.io/providers/amazon-forecast/), including the [Datasets API](https://apis.io/apis/amazon-forecast/amazon-forecast-datasets-api/), [Predictors API](https://apis.io/apis/amazon-forecast/amazon-forecast-predictors-api/) and [Forecasts API](https://apis.io/apis/amazon-forecast/amazon-forecast-forecasts-api/).

Export a year or more of your daily sales and run it through the end-to-end recipe to see what the next few weeks look like.
