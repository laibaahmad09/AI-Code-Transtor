# AI Code Translator

An intelligent code translation system powered by AI that converts code between multiple programming languages with advanced filtering and complexity analysis.

## Features

- **Multi-language Support**: Python ↔ JavaScript ↔ C++
- **AI-Powered Translation**: Uses CodeT5+ and custom T5 models
- **Clean Output**: Advanced filtering removes garbage and ensures proper syntax
- **Complexity Analysis**: Automatic time complexity detection (O(1), O(n), O(n²), etc.)
- **GPU Acceleration**: Optimized for CUDA/GPU training and inference
- **Google Colab Ready**: Pre-configured notebooks for cloud execution

## Supported Languages

| From → To | Status |
|-----------|--------|
| Python → JavaScript | ✅ |
| Python → C++ | ✅ |
| JavaScript → Python | ✅ |
| JavaScript → C++ | ✅ |
| C++ → Python | ✅ |
| C++ → JavaScript | ✅ |

## Technologies Used

- **AI Models**: CodeT5+, T5 Transformer Architecture
- **Deep Learning**: PyTorch, Transformers (Hugging Face)
- **Tokenization**: RobertaTokenizer
- **Code Analysis**: Python AST, Regular Expressions
- **Platform**: Google Colab, CUDA GPU Support

## Project Structure

```
AI Code Transtor/
├── README.md                           # Project documentation
├── AI_Code_Translator (1).ipynb        # Main translation notebook
├── Code_Translator_Colab.ipynb         # Training notebook
└── data set.txt                        # Training dataset
```

## Installation & Setup

### Google Colab (Recommended)
1. Open `AI_Code_Translator (1).ipynb` in Google Colab
2. Set runtime to GPU (Runtime → Change runtime type → GPU)
3. Run all cells sequentially

### Local Setup
```bash
pip install transformers torch accelerate sentencepiece
```

## Usage

### Basic Translation
```python
# Initialize translator
ai_translator = ImprovedAICodeTranslator()

# Translate code
result = ai_translator.translate(
    code="def factorial(n):\n    return 1 if n <= 1 else n * factorial(n-1)",
    from_lang="python",
    to_lang="javascript"
)
print(result)
```

### Expected Output
```javascript
function factorial(n) {
    return n <= 1 ? 1 : n * factorial(n - 1);
}
```

## Model Architecture

- **Base Model**: T5 Transformer (512 dimensions, 6 layers)
- **Training Data**: 100+ code examples across languages
- **Optimization**: AdamW optimizer with linear scheduling
- **Filtering**: Multi-stage cleaning for production-ready code

## Complexity Analysis

The system automatically detects:
- **O(1)** - Constant time operations
- **O(n)** - Linear algorithms
- **O(n²)** - Nested loops
- **O(2^n)** - Recursive functions

## Example Translations

### Python to JavaScript
**Input (Python):**
```python
def binary_search(arr, target):
    left, right = 0, len(arr) - 1
    while left <= right:
        mid = (left + right) // 2
        if arr[mid] == target:
            return mid
        elif arr[mid] < target:
            left = mid + 1
        else:
            right = mid - 1
    return -1
```

**Output (JavaScript):**
```javascript
function binarySearch(arr, target) {
    let left = 0, right = arr.length - 1;
    while (left <= right) {
        let mid = Math.floor((left + right) / 2);
        if (arr[mid] === target) {
            return mid;
        } else if (arr[mid] < target) {
            left = mid + 1;
        } else {
            right = mid - 1;
        }
    }
    return -1;
}
```

## Advanced Features

### Clean Output Filtering
- Removes HTML entities and garbage patterns
- Language-specific syntax validation
- Proper indentation and formatting
- Error handling for invalid translations

### Training Dataset
- 100+ carefully curated code examples
- Covers basic to advanced programming concepts
- Balanced distribution across all language pairs
- Includes algorithms, data structures, and utilities

## Getting Started

1. **Quick Start**: Open `AI_Code_Translator (1).ipynb` in Google Colab
2. **Training**: Use `Code_Translator_Colab.ipynb` to train custom models
3. **Dataset**: Modify `data set.txt` to add more training examples

## Performance

- **Model Size**: ~50M parameters
- **Training Time**: ~2-3 hours on T4 GPU
- **Inference Speed**: <1 second per translation
- **Accuracy**: High-quality translations with proper syntax

## Contributing

1. Add more training examples to `data set.txt`
2. Improve filtering algorithms
3. Add support for more programming languages
4. Enhance complexity analysis features

## License

This project is open source and available under the MIT License.

## Links

- **CodeT5+ Model**: [Salesforce/codet5p-220m](https://huggingface.co/Salesforce/codet5p-220m)
- **Google Colab**: Ready-to-use notebooks included
- **PyTorch**: Deep learning framework
- **Transformers**: Hugging Face library