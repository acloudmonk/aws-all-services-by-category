# Amazon Forecast

[Machine Learning & Artificial Intelligence](README.md) · [Amazon SageMaker AI](amazon-sagemaker-ai.md) · [AWS Quick](../analytics/aws-quick.md)

Amazon Forecast generates predictions from historical time-series data for existing customers. Its dataset, evaluation, and output contracts are useful when comparing forecasting alternatives. Read a legacy forecasting workflow and compare its backtests with a reproducible baseline. References reviewed December 8, 2026.

## Official documentation and service essentials

| Resource | Use it for |
| --- | --- |
| [User guide](https://docs.aws.amazon.com/forecast/latest/dg/) | Read the core service model and supported workflows. |
| [Official FAQ](https://aws.amazon.com/forecast/faqs/) | Check common questions and service scope. |
| [Pricing](https://aws.amazon.com/forecast/pricing/) | Review billing units and related charges. |
| [API reference](https://docs.aws.amazon.com/forecast/latest/dg/api-reference.html) | Review request shapes, operations, and configuration settings. |
| [Endpoints and quotas](https://docs.aws.amazon.com/general/latest/gr/forecast.html) | Check regional connectivity and service limits. |
| [Getting started](https://docs.aws.amazon.com/forecast/latest/dg/howitworks-predictor.html) | Walk through the first supported workflow. |

## Topic-wise references

| Topic | What to understand |
| --- | --- |
| [Datasets and predictors](https://docs.aws.amazon.com/forecast/latest/dg/howitworks-datasets-groups.html) | Identify forecast frequency, item identity and target time series fields. When using related time series, confirm which values are knowable through the horizon. |
| [Backtest accuracy and quantiles](https://docs.aws.amazon.com/forecast/latest/dg/metrics.html) | Use chronological holdouts and compare metrics at the actual planning horizon. Read forecast quantiles as different inventory trade-offs. AWS restricts Forecast onboarding to existing customers. |
| [Migration to SageMaker Canvas](https://aws.amazon.com/blogs/machine-learning/transition-your-amazon-forecast-usage-to-amazon-sagemaker-canvas/) | Use AWS's transition guide to compare a replacement against existing data contracts, forecast horizon and evaluation evidence. |

### Compare weekly inventory predictions

**Design exercise** using fictional inputs.

Three synthetic evaluation weeks demand 10, 20 and 15 units. A legacy predictor returns 12, 18 and 18. A seasonal baseline predicts 10, 10 and 15.

Compute each model's total absolute error divided by total demand on the same horizon. Review underprediction separately when stockouts matter.

A model can win the aggregate metric and miss busy weeks. Use multiple chronological windows and separate service-level criteria for important categories.

| Week | Actual | Legacy forecast | Seasonal baseline |
| --- | ---: | ---: | ---: |
| 1 | 10 | 12 | 10 |
| 2 | 20 | 18 | 10 |
| 3 | 15 | 18 | 15 |

The legacy forecast scores 7/45 or about 15.6% weighted absolute percentage error. The baseline scores 10/45 or about 22.2%. The second week deserves a separate underforecast review.

## Development and troubleshooting tools

| Symptom | First checks and evidence | References |
| --- | --- | --- |
| A backtest looks unusually good | Check whether future related-series values were available at the planning cutoff and whether the split used the intended horizon. | [AWS guidance](https://docs.aws.amazon.com/forecast/latest/dg/related-time-series-datasets.html) |

## Videos and training

Use public recordings as viewing material. Check documentation for current behavior, interface details, and supported options.

Historical console recordings use previous forecasts, predictors and pricing. Read the current AWS migration guidance before planning adoption.

### Foundations

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [Amazon Forecast Tutorial \| How to use Amazon Forecast Service \| AWS Forecast Demo using Retail Data](https://www.youtube.com/watch?v=LHn4-l2xWaQ) | Infinite Dreams | 2023-10 | Walk through a historical retail forecasting dataset and prediction workflow. |

### Topic deep dives

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [Episode 3 - Improve Demand Forecasting to Reduce Excess Inventory \| Amazon Web Services](https://www.youtube.com/watch?v=g_Ix6ycyox8) | Amazon Web Services | 2024-08 | Connect demand forecasting to an inventory decision. |

### Architecture and project walkthroughs

| Video | Creator | Published | Focus |
| --- | --- | --- | --- |
| [AWS re:Invent 2020: Building a successful inventory planning solution with Amazon Forecast](https://www.youtube.com/watch?v=K7MaDbn8_l0) | AWS Events | 2021-02 | Review an end-to-end inventory planning architecture and its evidence. |

## DevOps and infrastructure as code

| Tool or workflow | What to inspect or automate | References |
| --- | --- | --- |
| Configuration and change review | Capture source versions, horizon, splits and output schema for migration. Compare with an independent baseline before changing the workload. | [Creating a predictor](https://docs.aws.amazon.com/forecast/latest/dg/howitworks-predictor.html) |
| AWS CLI and SDK | Inspect the request and response for `list-predictors`. Compare service state and identifiers with those expected in the worked example. | [CLI list-predictors](https://docs.aws.amazon.com/cli/latest/reference/forecast/list-predictors.html) · [Boto3 forecast](https://boto3.amazonaws.com/v1/documentation/api/latest/reference/services/forecast.html) |
| CI/CD or operational review | Use the worked example to define the expected result and the evidence required before approving a configuration change. Review the rollback or handoff where applicable. | [Creating a predictor](https://docs.aws.amazon.com/forecast/latest/dg/howitworks-predictor.html) |

## Security and enterprise architecture

| Design concern | What to review |
| --- | --- |
| Security and operational ownership | Give owners responsibility for input retention, forecasts, late data and reprocessing. Limit access to assumptions such as marketing schedules and planned inventory. [Forecast security](https://docs.aws.amazon.com/forecast/latest/dg/security.html) |

## Study plan

| Step | Study or activity | Expected outcome |
| --- | --- | --- |
| 1 | Read and map the core concepts | Identify target and related series. |
| 2 | Work through the example | Calculate the two errors by hand. |
| 3 | Check operational evidence | Choose the replay and operating checks for a supported replacement. |

## Start-here bookmarks

- [Overview](https://docs.aws.amazon.com/forecast/latest/dg/) for service boundaries and terminology.
- [Datasets and predictors](https://docs.aws.amazon.com/forecast/latest/dg/howitworks-datasets-groups.html) for the first design decision.
- [Migration to SageMaker Canvas](https://aws.amazon.com/blogs/machine-learning/transition-your-amazon-forecast-usage-to-amazon-sagemaker-canvas/) for a workflow or operating concern to review next.
