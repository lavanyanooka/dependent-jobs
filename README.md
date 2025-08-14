# GitHub Actions Dependent Jobs Demo

This repository demonstrates how to use dependent jobs in GitHub Actions and how to pass data between jobs using outputs.

## Workflow Overview

- **Job 1: generate_data**
  - Generates a random number and saves it as an output.
- **Job 2: consume_data**
  - Depends on `generate_data`.
  - Receives the random number from the previous job and prints it.

## Usage

The workflow file is located at `.github/workflows/dependent-jobs-demo.yml`.

To see the demo in action, push any commit to the repository or run the workflow manually from the Actions tab.
