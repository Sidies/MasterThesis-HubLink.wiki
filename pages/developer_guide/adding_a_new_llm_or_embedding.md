---
title: Adding a new LLM or Embedding Model Endpoint
---

This page explains how to add a new Large Language Model (LLM) or embedding model endpoint to the SQA system. The LLM can be queried using prompting and the embedding model can be used to create embeddings for texts.

The SQA system already provides several Endpoints including:
- OpenAI
- Huggingface
- Ollama
- GoogleAI

In the following we are going to explain how to add a new LLM or embedding model endpoint to the SQA system.

> **Note:** The SQA system is designed to work with Langchain models. Consequently, the LLMs and embedding models need to be compatible with [Langchain](https://python.langchain.com/docs/introduction/). 

## Adding a new LLM or Embedding Model Endpoint

Both LLMs and embedding model endpoints are located in the `core/language_model/implementations` folder: [[../blob/experiments/sqa-system/sqa_system/core/language_model/implementations]]. To add a new model, you need to create a new Python file for the model in the `implementations` folder. The file name should be the name of the model. Inside of the file, you can then add your Python implementations for the model. 

### Implementation of an LLM Endpoint

The LLM endpoint should be added as a subclass of the `LLMAdapter` class located in the `core/language_model/base` folder: [[../blob/experiments/sqa-system/sqa_system/core/language_model/base]]. The `LLMAdapter` class is a base class for all LLMs in the SQA system. It provides a common interface for all LLMs. 

You need to implement two methods in the class:

- `validate()`: This method is used to validate whether the LLM model is ready to be used. It should check whether the model is available and can be used for inference.
- `prepare()`: This method is used to prepare the LLM for inference. For example it can load the model or prepare the API key.

### Implementation of an Embedding Endpoint

The embedding endpoint should be added as a subclass of the `EmbeddingAdapter` class located in the `core/language_model/base` folder: [[../blob/experiments/sqa-system/sqa_system/core/language_model/base]]. The `EmbeddingAdapter` class is a base class for all embedding models in the SQA system. It provides a common interface for all embedding models.

You need to implement two methods in the class:

- `validate()`: This method is used to validate whether the embedding model is ready to be used. It should check whether the model is available and can be used for transforming text into embeddings.
- `prepare()`: This method is used to prepare the embedding model for inference. For example it can load the model or prepare the API key.


### Registration in the Factory
After the implementation of the LLM or Embedding endpoint, you need to register it. First, you need to add the endpoint in the enums located in the `core/language_model/enums` folder: [[../blob/experiments/sqa-system/sqa_system/core/language_model/enums]]. The enums are used to map the LLM endpoint to a string which can then be used in the configurations to specify the LLM endpoint to use:

```Python
class EndpointType(Enum):
    """
    The following enum stores all the Endpoints that the SQASystem supports.

    It is used by the LLMProvider for determining which Endpoint to load 
    given the config.
    """
    HUGGINGFACE = "HuggingFace"
    OPENAI = "OpenAI"
    OLLAMA = "Ollama"
    GOOGLEAI = "GoogleAI"
    # Add your new endpoint here

class EndpointEnvVariable(Enum):
    """
    Each endpoint has a corresponding environment variable that stores the API key.
    Using this enum we map the endpoint to the environment variable. 

    This allows other classes to store the API key in the environment variable
    before running the corresponding endpoint.
    """
    HUGGINGFACE_API_TOKEN = "HUGGINGFACEHUB_API_TOKEN"
    OPENAI_API_KEY = "OPENAI_API_KEY"
    GOOGLE_API_KEY = "GOOGLE_API_KEY"
    # Add your new endpoint here

    @staticmethod
    def get_env_variable(endpoint_type: EndpointType) -> "EndpointEnvVariable":
        """
        Returns the environment variable for the specified LLM endpoint.

        Args:
            endpoint_type (EndpointType): The type of LLM endpoint.

        Returns:
            EndpointEnvVariable: The environment variable for the specified LLM endpoint.
        """
        if endpoint_type == EndpointType.HUGGINGFACE:
            return EndpointEnvVariable.HUGGINGFACE_API_TOKEN
        if endpoint_type == EndpointType.OPENAI:
            return EndpointEnvVariable.OPENAI_API_KEY
        if endpoint_type == EndpointType.GOOGLEAI:
            return EndpointEnvVariable.GOOGLE_API_KEY
        # Add your new endpoint here
        raise ValueError(f"Invalid endpoint type: {endpoint_type}")
```

Afterwards, the endpoint needs to be added to the `LLMProvider` class located in the `core/language_model/llm_provider.py` file: [[../blob/experiments/sqa-system/sqa_system/core/language_model/llm_provider.py]]. The `LLMProvider` class is responsible for creating instances of the LLM endpoints based on the configuration. It provides three methods where you need to add the new endpoint:

- `get_llm_adapter()`: This method is used to create an instance of the LLM endpoint based on the configuration. You need to add the new endpoint to the `if` statement that checks the type of the endpoint.
- `get_embedding_adapter()`: This method is used to create an instance of the embedding endpoint based on the configuration. You need to add the new endpoint to the `if` statement that checks the type of the endpoint.
- `validate_endpoint()`: This method is used to validate whether the LLM or embedding endpoints API keys are present. You need to add the new endpoint to the `if` statement that checks the type of the endpoint.

🥳 That's it! You have successfully added a new LLM or Embedding endpoint to the SQA system which can now be used in configurations to access these models.