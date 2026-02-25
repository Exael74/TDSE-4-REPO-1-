# LangChain LLM Chain Implementation

This repository contains a complete implementation of LangChain LLM Chain fundamentals, following the [LangChain Quickstart Guide](https://docs.langchain.com/oss/python/langchain/quickstart). This project demonstrates practical application of core LangChain concepts through an interactive Jupyter Notebook.

## Table of Contents

- [Project Overview](#project-overview)
- [Prerequisites](#prerequisites)  
- [Installation](#installation)
- [Implementation Notebook](#implementation-notebook)
- [Project Structure](#project-structure)
- [Technical Implementation](#technical-implementation)
- [Troubleshooting](#troubleshooting)

## Project Overview

This project demonstrates the fundamental concepts of **LangChain** through a complete implementation in an interactive Jupyter Notebook:

### Implementation Features:

• **Prompt Templates** - Dynamic, reusable prompts implementation  
• **LLM Integration** - Complete OpenAI models integration  
• **Chain Construction** - Functional LLM processing pipelines  
• **Interactive Examples** - Working code demonstrations  
• **Best Practices** - Error handling and optimization implementation  

### Implementation Structure:

The notebook demonstrates these concepts through practical sections:

1. **Setup & Configuration** - Environment and API setup
2. **Basic Concepts** - Understanding LangChain components  
3. **Hands-on Examples** - Interactive coding exercises
4. **Advanced Patterns** - Complex prompt templates and chains
5. **Performance Analysis** - Measuring and optimizing responses
6. **Final Project** - Complete LangChain application

## Prerequisites

- Python 3.8 or higher
- Jupyter Notebook or JupyterLab
- OpenAI API key
- Internet connection

## Installation

### 1. Clone the Repository

```bash
git clone https://github.com/Exael74/TDSE-4-REPO-1-.git
cd TDSE-4-REPO-1-
```

### 2. Create Virtual Environment

```bash
# Windows
python -m venv venv
venv\Scripts\activate

# macOS/Linux
python3 -m venv venv
source venv/bin/activate
```

### 3. Install Dependencies

```bash
pip install -r requirements.txt
```

### 4. Set Up Environment Variables

1. Copy the example environment file:
   ```bash
   cp .env.example .env
   ```

2. Edit `.env` file and add your OpenAI API key:
   ```
   OPENAI_API_KEY=your_actual_api_key_here
   ```

## Implementation Notebook

The main implementation is provided as an interactive Jupyter Notebook:

### [langchain_tutorial.ipynb](langchain_tutorial.ipynb)

**Run the implementation:**

```bash
# Launch Jupyter Notebook
jupyter notebook langchain_tutorial.ipynb

# Or use JupyterLab
jupyter lab langchain_tutorial.ipynb
```

### Interactive Features:

- **Complete Implementation**: Step-by-step working code demonstrations
- **Live Examples**: Execute code cells to see implementation results  
- **Functional Components**: Working practice sections with real implementations
- **Performance Analysis**: Implemented response time measurement and optimization
- **Full Application**: Complete LangChain application implementation

### Notebook Sections:

1. **Environment Setup** - Install and configure dependencies
2. **LangChain Basics** - Core concepts and components
3. **Prompt Engineering** - Creating effective prompt templates  
4. **Chain Building** - Connecting prompts with LLMs
5. **Interactive Examples** - Multiple use cases and scenarios
6. **Advanced Techniques** - Custom chains and optimization
7. **Final Project** - Complete LangChain implementation system class

## Project Structure

```
TDSE-4-REPO-1-/
├── langchain_tutorial.ipynb    # Main interactive implementation
├── requirements.txt            # Python dependencies
├── .env.example               # Environment variables template
├── .gitignore                 # Git exclusions
└── README.md                  # This documentation
```

## Technical Implementation

By examining this implementation, you can understand:

### Master LangChain Fundamentals:
- Architecture and core components implementation
- Effective Prompt Templates creation and usage
- LLM Chains construction for various applications
- Different types of language model interactions handling

### Practical Skills:
- Set up and configure LangChain with OpenAI
- Debug and optimize LLM Chain performance  
- Create reusable templates for different use cases
- Implement error handling and best practices

### Build Real Applications:
- Educational Q&A systems
- Content generation pipelines
- Interactive AI assistants
- Custom LangChain implementations

## Implementation Preview

### Interactive Development Experience

![Jupyter Implementation](https://img.shields.io/badge/Jupyter-Implementation-orange?logo=jupyter)

The notebook provides:
- **Code Examples**: Live, executable cells showing LangChain in action
- **Explanations**: Detailed markdown sections explaining concepts
- **Exercises**: Interactive practice problems
- **Results**: Immediate feedback from running code cells

### Sample Implementation Section

```python
# Create your first LangChain prompt template
from langchain.prompts import PromptTemplate

prompt = PromptTemplate(
    input_variables=["topic"],
    template="Explain {topic} in simple terms with examples."
)

# Test the template
formatted_prompt = prompt.format(topic="Machine Learning")
print(formatted_prompt)
```

**Output:**
```
Explain Machine Learning in simple terms with examples.
```

## Troubleshooting

### Common Issues

1. **Missing API Key Error**
   ```
   Error: Please set your OPENAI_API_KEY in the .env file
   ```
   **Solution**: Ensure your `.env` file contains a valid OpenAI API key

2. **Import Errors**
   ```
   ModuleNotFoundError: No module named 'langchain'
   ```
   **Solution**: Make sure you've activated your virtual environment and installed requirements

3. **API Rate Limit**
   ```
   Error: Rate limit exceeded
   ```
   **Solution**: Wait a moment and try again, or check your OpenAI usage limits

### Getting Help

- Check the [LangChain Documentation](https://docs.langchain.com/)
- Review [OpenAI API Documentation](https://platform.openai.com/docs)


## Technical Resources

- [LangChain Quickstart](https://docs.langchain.com/oss/python/langchain/quickstart)
- [OpenAI API Documentation](https://platform.openai.com/docs)
- [Streamlit Documentation](https://docs.streamlit.io/)

## Contributing

This is an educational project. Feel free to:
- Experiment with different prompt templates
- Add new features or interfaces
- Improve error handling and user experience

## License

This project is created for educational purposes as part of TDSE coursework.

---

**Author**: Stiven Esneider Pardo Gutierrez
**Date**: February 2026
