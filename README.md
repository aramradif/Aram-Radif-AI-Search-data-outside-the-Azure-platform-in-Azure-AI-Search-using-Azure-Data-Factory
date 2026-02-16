# Aram-Radif-AI-Search-data-outside-the-Azure-platform-in-Azure-AI-Search-using-Azure-Data-Factory

AzureAI-Search-DataFactory/
│
├─ README.md
├─ appsettings.json
├─ Program.cs
├─ ExponentialBackoff.cs
├─ DataGenerator.cs
├─ OptimizeDataIndexing/
│   ├─ TestBatchSizesAsync.cs
│   └─ IndexDataAsync.cs
├─ SampleData/
│   └─ customers.json
└─ .gitignore

# Azure AI Search Data Indexing using Azure Data Factory & Push API

## Overview

This project demonstrates how to **push external data into Azure AI Search** using:

- **Azure Data Factory (ADF)** pipelines
- **Azure AI Search REST API** 
- **.NET Core (C#)** for optimized indexing with batching, threading, and exponential backoff.

By the end, you'll learn to:

- Copy data from any external source into an Azure AI Search Index.
- Use the **Search REST API** and **Azure.Search.Documents** SDK to efficiently index large datasets.
- Optimize indexing performance with **threading** and **batch size tuning**.
- Handle failures using **exponential backoff retry strategy**.

---

## Project Structure

- `Program.cs` – Main application that demonstrates indexing documents into Azure AI Search.
- `appsettings.json` – Configuration file with your search service endpoint, API key, and index name.
- `ExponentialBackoff.cs` – Implements retry strategy for failed batch uploads.
- `DataGenerator.cs` – Generates sample data (e.g., Hotel or customer records) for indexing.
- `OptimizeDataIndexing/` – Contains helper methods for batch size testing and indexing.
- `SampleData/customers.json` – Example JSON data for Azure AI Search indexing.

---

## Setup

1. **Azure Resources**
   - Create an Azure AI Search service.
   - Create a search index with fields that match your JSON document structure.

2. **Configure `appsettings.json`**

```json
{
  "SearchServiceUri": "https://<YOUR_SEARCH_SERVICE>.search.windows.net",
  "SearchServiceAdminApiKey": "<YOUR_ADMIN_KEY>",
  "SearchIndexName": "<YOUR_INDEX_NAME>"
}

--

Aram Radif 
