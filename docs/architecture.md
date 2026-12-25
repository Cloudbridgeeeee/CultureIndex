# CultureIndex: proposed AWS architecture

CultureIndex runs on AWS so plant data can be collected reliably from the floor, each customer's process data stays isolated, and every prediction can be traced back to the readings behind it.

## Request flow

1. Fermenters and labs
2. AWS IoT SiteWise
3. Amazon S3
4. AWS Lambda
5. SageMaker AI
6. DynamoDB
7. Brewer review
8. Bedrock summary

## Services

### AWS IoT SiteWise

**Role:** Collect plant sensor data

Gathers temperature, pressure, dissolved oxygen and flow tags from fermenters and bioreactors through an on-site gateway, organised by vessel and line.

### Amazon S3

**Role:** Store files and history

Keeps lab sheets, shift notes and historical batch exports with encryption, versioning and per-plant prefixes.

### AWS Lambda

**Role:** Parse and align records

Parses uploaded lab sheets and notes, matches each record to a batch ID and aligns it with sensor time.

### Amazon SageMaker AI

**Role:** Train and host deviation models

Trains batch-comparison and deviation models on reviewed outcomes, evaluating every new version before it scores live batches.

### Amazon DynamoDB

**Role:** Keep alerts, decisions and lessons

Stores alerts, reviewer decisions, investigation outcomes and operator lessons with fast reads for the workspace.

### Amazon Bedrock

**Role:** Draft summaries and structure notes

Turns free-text shift notes into structured observations and drafts batch summaries grounded in the batch record, for a person to edit.

## Principles

- **Recipes stay private**. Each plant's data and recipes stay in its own isolated environment, in the AWS region agreed with the customer.
- **Predictions are traceable**. Raw readings are versioned and never edited; every alert links to the readings and notes behind it.
- **Grows with the plant**. Managed services handle new vessels and lines without extra servers to look after.

## Safeguards

- **People decide**. CultureIndex suggests. Brewers, process engineers and quality staff decide on any adjustment, batch hold, release or disposal.
- **Explainable alerts**. Each alert shows the readings, lab results and similar batches behind it, so the team can challenge it.
- **No control of equipment**. CultureIndex reads data only. It never writes to control systems or changes setpoints.
- **Protected know-how**. Recipes and operator lessons are encrypted, role-controlled and never used to train models for other customers.

## MVP scope

We start with a small group of fermenters on one line. Your team shares sensor exports, lab sheets and shift notes for recent batches; CultureIndex builds batch timelines and flags deviations, and your brewers review them with us.

- Sensor, lab and note import for one line
- Batch timelines
- Deviation alerts with confidence
- Ranked investigation priorities
- Monthly batch consistency report
