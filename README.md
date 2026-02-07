@@ -13,63 +13,74 @@ This repository contains data files used in Azure AI Search quickstarts, tutoria

This repository also contains an [**ARCHIVE** folder](#archive) for previously published data files that are no longer used in samples or docs. 

It previously included a STOPWORDS.MD file. This file is now in the Reference section of the Azure AI Search documentation. [Stopwords reference (Microsoft analyzers)](https://docs.microsoft.com/azure/search/reference-stopwords) is the new location.
It previously included a STOPWORDS.MD file. This file is now in the Reference section of the Azure AI Search documentation. [Stopwords reference (Microsoft analyzers)](https://learn.microsoft.com/azure/search/reference-stopwords) is the new location.

## AI-enrichment-mixed-media
## ai-enrichment-mixed-media

This folder contains 14 files of mixed content types, including HTML, JPG, PDF, PowerPoint, Word, PNG, and TXT files. These files are used to demonstrate the breadth of skillset processing of multiple content types using a combination of built-in skills. This sample data is intended for upload to an Azure Blob storage container, and then referenced from an indexer's data source object.
Contains 14 files of mixed content types, including HTML, JPG, PDF, PowerPoint, Word, PNG, and TXT files. These files are used to demonstrate the breadth of skillset processing of multiple content types using a combination of built-in skills. This sample data is intended for upload to an Azure Blob storage container, and then referenced from an indexer's data source object.

**Used in:** [Quickstart: Create a skillset](https://docs.microsoft.com/azure/search/cognitive-search-quickstart-blob)
**Used in:** [Quickstart: Create a skillset](https://learn.microsoft.com/azure/search/cognitive-search-quickstart-blob)

## NY Philharmonic
## good-books

This folder contains JSON files of nested JSON arrays. There is one folder with one JSON file that you can run on the free tier. A second folder provides more files if you want to work with larger data.
Contains a CSV file containing 10,000 book titles.

**Used in:** [Index Azure JSON blobs tutorial](https://docs.microsoft.com/azure/search/search-semi-structured-data)
**Used in:** [Tutorial: Add search to static web apps](https://learn.microsoft.com/azure/search/tutorial-csharp-overview)

## Good-books
## health-plan

This folder includes a CSV file containing 10,000 book titles.
PDFs containing fictitious health plan data for Northwind and Contoso.

## Health-plan
**Used in:** [Quickstart: Vector search](https://learn.microsoft.com/azure/search/search-get-started-vector), and [Chunk and vectorize by document layout or structure](https://learn.microsoft.com/azure/search/search-how-to-semantic-chunking).

PDFs containing fictitious health plan data for Northwind and Contoso.
## hotelreviews

## Hotels data
Contains two files from an open-source Kaggle dataset:

The Hotels folder contains fictitious demo data for quickstarts, tutorials, and code examples. We used Azure OpenAI GPT-35-turbo to generate a portion of the data. Any resemblance to actual hotels or related businesses is unintentional. This is the default data set for many Azure AI Search samples. It consists of 50 hotels across the United States and includes data to support all query types, including geospatial filters. It is structured and sized to run on the free tier. 
+ A CSV file provides data consisting of customer reviews of various fictional hotels in Europe. You can use this data in AI enrichment tutorials, applying sentiment analysis, language detection, and text translation. When indexing content from a CSV file, be sure to select a parsing mode so that individual documents can be created for each line in the file.

Hotels demo data is provided in multiple formats to support different consumption models. The data is identical regardless of how you load it. Data files are in JSON, but there are several versions depending on whether you are uploading it Azure Cosmos DB or pushing it to an index in Azure AI Search. 
+ A JSON file provides a skillset definition.

### Hotels-json-documents
**Used in:** [knowledge store articles](https://learn.microsoft.com/azure/search/knowledge-store-create-rest)

This sample data set consists of 5 JSON documents containing structured JSON, used for evaluating or testing JSON blob indexing. Each file consists of hotel information, an address complex field, and a rooms complex collection. The blob indexer can detect and match this JSON structure through equivalent fields in a search index.
## hotels

### Hotels-sql
Contains fictitious demo data for quickstarts, tutorials, and code examples. We used Azure OpenAI GPT-35-turbo to generate a portion of the data. Any resemblance to actual hotels or related businesses is unintentional. This is the default data set for many Azure AI Search examples and queries. It consists of 50 hotels across the United States and includes data to support all query types, including geospatial filters. It is structured and sized to run on the free tier. 

This is a SQL script that creates a database, a table, and inserts 12 rows of partial hotel information. 
Hotels demo data is provided in multiple formats to support different consumption models. Some data files contain a small number of hotels.

## HotelReviews
## nasa-e-book

This folder contains two files from an open-source Kaggle dataset:
Content from [NASA's earth book (February 2019)](https://earthobservatory.nasa.gov/features/earth-book-2019) is used in conceptual examples that explain semantic search and answers. This folder contains a collection of PDFs from NASA's downloadable books site. The folder includes intact versions of the entire book as single PDF file. A subfolder contains per-page extractions as separate PDF files for both images and text, as well as text-only pages to facilitate indexing on service tiers that have lower limits.

+ A CSV file provides data consisting of customer reviews of various fictional hotels in Europe. You can use this data in AI enrichment tutorials, applying sentiment analysis, language detection, and text translation. When indexing content from a CSV file, be sure to select a parsing mode so that individual documents can be created for each line in the file.
The first 10 PDFs in \azure-search-sample-data\nasa-e-book\text-only are used in entity recognition and entity linking skills processing demos.

+ A JSON file provides a skillset definition.
This folder also contains [Earth at Night](https://www.nasa.gov/stem-content/earth-at-night-e-book/) in PDF and JSON formats.

**Used in:** [Create a knowledge store](https://docs.microsoft.com/azure/search/knowledge-store-create-portal)
**Used in:** [Tutorial: Build a RAG solution](https://learn.microsoft.com/azure/search/tutorial-rag-build-solution) and multiple [agentic retrieval](https://learn.microsoft.com/azure/search/search-agentic-retrieval-concept) examples.

## NASA e-books
## ny-philharmonic

Content from [NASA's earth book (February 2019)](https://earthobservatory.nasa.gov/features/earth-book-2019) is used in conceptual examples that explain semantic search and answers. This folder contains a collection of PDFs from NASA's downloadable books site. The folder includes intact versions of the entire book as single PDF file. A subfolder contains per-page extractions as separate PDF files for both images and text, as well as text-only pages to facilitate indexing on service tiers that have lower limits.
Contains JSON files of nested JSON arrays. There is one folder with one JSON file that you can run on the free tier. A second folder provides more files if you want to work with larger data.

The first 10 PDFs in \azure-search-sample-data\nasa-e-book\text-only are used in entity recognition and entity linking skills processing demos.
**Used in:** [Index Azure JSON blobs tutorial](https://docs.microsoft.com/azure/search/search-semi-structured-data)

## state-parks

Contains CSV files for two state parks.

**Used in:** [Tutorial: Index permission metadata from ADLS Gen2 and query with permission-filtered results](https://learn.microsoft.com/azure/search/tutorial-adls-gen2-indexer-acls)

## Unsplash images
## sustainable-ai-pdf

Images from [https://unsplash.com/s/photos/landmark](https://unsplash.com/s/photos/landmark) and [https://unsplash.com/s/photos/](https://unsplash.com/s/photos/) are used in OCR and image analysis skills processing demos. There are ten images in each folder. 
Contains PDFs with text and images for multimodal scenarios.

**Used in:** [Quickstart: Search for multimodal content in the Azure portal](https://learn.microsoft.com/azure/search/search-get-started-portal-image-search), [Tutorial: Vectorize images and text](https://learn.microsoft.com/azure/search/tutorial-document-extraction-multimodal-embeddings), [Tutorial: Vectorize from a structured document layout]https://learn.microsoft.com/azure/search/tutorial-document-layout-multimodal-embeddings(), [Tutorial: Verbalize images using generative AI](https://learn.microsoft.com/azure/search/tutorial-document-extraction-image-verbalization), [Tutorial: Verbalize images from a structured document layout](https://learn.microsoft.com/azure/search/tutorial-document-layout-image-verbalization).

## unsplash-images

Contains images from [https://unsplash.com/s/photos/landmark](https://unsplash.com/s/photos/landmark) and [https://unsplash.com/s/photos/](https://unsplash.com/s/photos/) are used in OCR and image analysis skills processing demos. There are ten images in each folder. 

+ The "jpg-landmarks" folder contains photos of well-known buildings and structures. It's used to demonstrate image analysis.

+ The "jpg-signs" folder contains photos that include signs and is used to demonstrate OCR skillset processing.
