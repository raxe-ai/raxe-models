# RAXE ML Models

ML models for RAXE Community Edition L2 threat detection.

## Available Models

| Model | Size | Description |
|-------|------|-------------|
| `threat_classifier_int8_deploy` | ~107MB | INT8 quantized ONNX model for CPU inference |

## Installation

Models are automatically downloaded on first use:

```bash
pip install raxe
raxe scan "test prompt"  # Auto-downloads model on first use
```

Or download manually:

```bash
raxe models download
```

## Model Details

The INT8 model includes:
- **Embeddings model**: Converts text to dense vectors
- **Binary classifier**: Threat vs benign classification
- **Family classifier**: Categorizes threat type (PI, JB, etc.)
- **Subfamily classifier**: Fine-grained threat categorization
- **Label encoders**: JSON mappings for classification labels

### Performance

- Inference time: ~10ms per prompt
- Memory footprint: ~200MB loaded
- Accuracy: Comparable to FP32 with 4x size reduction

## License

These models are provided under the RAXE Community Edition license.
See [raxe-ai/raxe-ce](https://github.com/raxe-ai/raxe-ce) for details.
