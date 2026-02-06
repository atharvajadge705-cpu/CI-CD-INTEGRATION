# CI-CD-INTEGRATION

NAME : ATHARVA MANOJ JADGE

INTERN ID : CTIS2823

DOMAIN : CI/CD INTEGRATION

DURATION : 1 MONTH

MENTOR : NEELA SANTOSH

DISCRIPTION OF TASK HOW YOU PERFORMED AND WHAT YOU HAVE DONE AND PASTE CODES OF OUTPUT

OUTPUT..

name: CI Pipeline

on:
  push:
    branches: [ "main" ]
  pull_request:
    branches: [ "main" ]

jobs:
  build-and-test:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout Code
        uses: actions/checkout@v3

      - name: Set up Python
        uses: actions/setup-python@v4
        with:
ction
          python-version: '3.10'

      - name: Install Dependencies
        run: |
          pip install pytest

      - name: Run Tests
        run: |
          pytest --maxfail=1 --disable-warnings -q
