---
title: Adding a new Dataset
---

In the following page, we explain how a new dataset can be added to the SQA system. There are two types of datasets supported in the system:

- **QA Datasets**: These datasets consist of question-answer pairs. Their RAW format needs to be converted into a `QAPair` data object to be compatible with the SQA system. 
- **Publication Datasets**: These datasets consist of publications including their metadata and possibly full text. The RAW format of such datasets needs to be converted into a `Publication` data object to be compatible with the SQA system.

## Adding a new QA Dataset

If you have a dataset of question-answer pairs in formats such as CSV, JSON, or any other format, you need to import it into the SQA system by converting each entry into a `QAPair` object. The `QAPair` object is a data object that represents a question-answer pair in the SQA system. It is located in the `core/data/models` folder: [[../blob/experiments/sqa-system/sqa_system/core/data/models]]. At the core, the model provides the following properties:

- **uid**: A identfier that uniquely identifies the question-answer pair. 
- **question**: The question that is asked in the dataset.
- **golden_answer**: A possible answer to the question.
- **golden_doc_chunks**: (Optional) A list of chunks (e.g. Sentences) that are contained in the underlying data to support the answer.
- **golden_triples**: (Optional) A list of triples that are contained in the underlying Knowledge Graph to support the answer.
- **source_ids**: (Optional) A list of IDs that uniquely identify the publication source of the question-answer pair. This could be a DOI or any other identifier that is used in the publication dataset.
- **topic_entity_ids**: (Optional) A identifier that can be used by a retriever as an entry point into the Knowledge Graph. 
- **topic_entity_values**: (Optional) The textual value of the topic entity ID.
- **hops**: (Optional) The number of traversals in the graph that are needed to reach the answer from the topic entity ID.

A collection of such `QAPair` objects is called a `QADataset`. The `QADataset` model is located in the `core/data/models/dataset/implementations` folder: [[../blob/experiments/sqa-system/sqa_system/core/data/models/dataset/implementations]]. 

To convert your RAW data into a `QADataset` object, you need to implement a new `DataLoader` class. The `DataLoader` class is responsible for loading the data from the RAW format and converting it into a `QAPair` object. It is located in the `core/data/data_loader/base` folder: [[../blob/experiments/sqa-system/sqa_system/core/data/data_loader/base]]. The `DataLoader` class is a base class for all data loaders in the SQA system. It provides a common interface for all data loaders.

The only method that you need to implement in the class is the `load()` method. This method is used to load the data from the RAW format and convert it into a `QADataset` object.

Once you implemented the `load()` method, your loader implementation is finished. You now need to register the loader in the `DataLoaderFactory` class which we will explain [below](#registration-of-the-loader-in-the-factory). 


## Adding a new Publication Dataset

If you have a dataset of publications in formats such as CSV, JSON, or any other format, you need to import it into the SQA system by converting each entry into a `Publication` object. The `Publication` object is a data object that represents a publication in the SQA system. It is located in the `core/data/models` folder: [[../blob/experiments/sqa-system/sqa_system/core/data/models]]. At the core, the model provides the following properties:

- **doi**: A identifier that uniquely identifies the publication.
- **title**: The title of the publication.
- **authors**: (Optional) A list of authors of the publication.
- **url**: (Optional) The URL of the publication.
- **month**: (Optional) The month of the publication.
- **year**: (Optional) The year of the publication.
- **venue**: (Optional) The venue of the publication.
- **publisher**: (Optional) The publisher of the publication.
- **abstract**: (Optional) The abstract of the publication.
- **research_field**: (Optional) The research field of the publication.
- **full_text**: (Optional) The full text of the publication.
- **keywords**: (Optional) A list of keywords of the publication.
- **additional_fields**: (Optional) A dictionary of additional fields that are not covered by the above properties.

A collection of such `Publication` objects is called a `PublicationDataset`. The `PublicationDataset` model is located in the `core/data/models/dataset/implementations` folder: [[../blob/experiments/sqa-system/sqa_system/core/data/models/dataset/implementations]]. 

To convert your RAW data into a `PublicationDataset` object, you need to implement a new `DataLoader` class. The `DataLoader` class is responsible for loading the data from the RAW format and converting it into a `Publication` object. It is located in the `core/data/data_loader/base` folder: [[../blob/experiments/sqa-system/sqa_system/core/data/data_loader/base]]. The `DataLoader` class is a base class for all data loaders in the SQA system. It provides a common interface for all data loaders.

The only method that you need to implement in the class is the `load()` method. This method is used to load the data from the RAW format and convert it into a `PublicationDataset` object.

Once you implemented the `load()` method, your loader implementation is finished. You now need to register the loader in the `DataLoaderFactory` class which we will explain [below](#registration-of-the-loader-in-the-factory).

## Registration of the Loader in the Factory

The `DataLoaderFactory` class is responsible for creating instances of the data loaders based on their name. The factory is located in the `core/data/data_loader/factory/` folder: [[../blob/experiments/sqa-system/sqa_system/core/data/data_loader/factory]]. 

Once you have implemented either a `QADataset` or `PublicationDataset` loader, you need to register it in the factory. To do this, you need to modify two methods:

- `get_data_loader()`: This method is used to get the data loader by name. You need to add your loader by adding a new entry in the `if` statement that checks the name of the loader.
- `get_all_data_loaders()`: This method returns all types of a specific loader type which is either `Publication` or `Question_Answering`. You need to add your loader by adding a new entry in the `if` statement that checks the type of the loader where appropriate.

🥳 That's it! You have now added a new loader to either use publication or question-answering data with the SQA system.