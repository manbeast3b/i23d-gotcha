# Relight LoRA Integration

## Overview

This repository now supports the **Relight LoRA** from [dx8152/Qwen-Image-Edit-2509-Relight](https://huggingface.co/dx8152/Qwen-Image-Edit-2509-Relight), which is loaded **after** the Lightning LoRA to provide enhanced relighting capabilities for image editing.

## How It Works

The Relight LoRA is designed to work together with the Lightning LoRA:
1. **First**: Lightning LoRA is loaded (for fast 8-step inference)
2. **Second**: Relight LoRA is loaded (for enhanced relighting effects)

Both LoRAs are applied sequentially to the same pipeline, allowing you to benefit from both speed (Lightning) and relighting quality (Relight).

## Configuration

### Environment Variables

The Relight LoRA can be configured via environment variables:

```bash
# Enable/disable Relight LoRA (default: true)
USE_RELIGHT_LORA=true

# Relight LoRA repository (default: dx8152/Qwen-Image-Edit-2509-Relight)
QWEN_RELIGHT_LORA_REPO="dx8152/Qwen-Image-Edit-2509-Relight"

# Relight LoRA weight file name (default: Qwen-Edit-Relight.safetensors)
QWEN_RELIGHT_LORA_WEIGHT_NAME="Qwen-Edit-Relight.safetensors"
```

### Settings

The settings are defined in `pipeline_service/config/settings.py`:

```python
# Relight LoRA settings
use_relight_lora: bool = Field(default=True, env="USE_RELIGHT_LORA")
qwen_relight_lora_repo: str = Field(default="dx8152/Qwen-Image-Edit-2509-Relight", env="QWEN_RELIGHT_LORA_REPO")
qwen_relight_lora_weight_name: str = Field(default="Qwen-Edit-Relight.safetensors", env="QWEN_RELIGHT_LORA_WEIGHT_NAME")
```

## Usage

### Default Behavior

By default, the Relight LoRA is **enabled** and will be automatically loaded after the Lightning LoRA during pipeline initialization.

### Disabling Relight LoRA

To disable the Relight LoRA, set:

```bash
USE_RELIGHT_LORA=false
```

### Custom Configuration

You can customize the Relight LoRA repository and weight name:

```bash
# Use a different repository (if you have a custom fork)
QWEN_RELIGHT_LORA_REPO="your-username/Qwen-Image-Edit-2509-Relight"

# Use a different weight file name
QWEN_RELIGHT_LORA_WEIGHT_NAME="custom-relight-weight.safetensors"
```

## Implementation Details

### Loading Sequence

The LoRAs are loaded in `pipeline_service/modules/image_edit/qwen_manager.py`:

```python
# Load Lightning LoRA first
self.pipe.load_lora_weights(
    "lightx2v/Qwen-Image-Lightning",
    weight_name=self.settings.qwen_edit_base_model_path
)

# Load Relight LoRA after Lightning LoRA (if enabled)
if getattr(self.settings, 'use_relight_lora', True):
    logger.info("Loading Relight LoRA after Lightning LoRA...")
    try:
        self.pipe.load_lora_weights(
            self.settings.qwen_relight_lora_repo,
            weight_name=self.settings.qwen_relight_lora_weight_name
        )
        logger.success("Relight LoRA loaded successfully.")
    except Exception as e:
        logger.warning(f"Failed to load Relight LoRA: {e}. Continuing without Relight LoRA.")
```

### Error Handling

If the Relight LoRA fails to load (e.g., network issues, missing file), the system will:
- Log a warning message
- Continue without the Relight LoRA
- The pipeline will still work with just the Lightning LoRA

## Relight LoRA Features

According to the [HuggingFace model card](https://huggingface.co/dx8152/Qwen-Image-Edit-2509-Relight):

- **Image Fusion**: Enhanced image editing with relighting capabilities
- **Trigger Word**: Use "重新照明" (relighting) in prompts for relighting effects
- **Example Prompt**: "重新照明,使用窗帘透光（柔和漫射）的光线对图片进行重新照明"
  - Translation: "Relighting, using the soft, diffuse light from the curtains to relight the image"

## Benefits

1. **Enhanced Lighting**: Better control over lighting conditions in edited images
2. **Flexible**: Can be enabled/disabled via configuration
3. **Robust**: Graceful fallback if loading fails
4. **Compatible**: Works seamlessly with Lightning LoRA

## Troubleshooting

### Relight LoRA Not Loading

1. **Check HuggingFace Access**: Ensure you have access to the repository
2. **Check Network**: Verify internet connection for downloading weights
3. **Check Logs**: Look for error messages in the logs
4. **Verify Settings**: Confirm `USE_RELIGHT_LORA=true` in your environment

### Performance Impact

- **Memory**: Minimal additional memory usage (~few MB for LoRA weights)
- **Speed**: Negligible impact on inference speed
- **Quality**: Enhanced relighting quality in edited images

## References

- **Relight LoRA Repository**: [dx8152/Qwen-Image-Edit-2509-Relight](https://huggingface.co/dx8152/Qwen-Image-Edit-2509-Relight)
- **Lightning LoRA Repository**: [lightx2v/Qwen-Image-Lightning](https://huggingface.co/lightx2v/Qwen-Image-Lightning)
- **Model Card**: See the HuggingFace page for detailed usage instructions and examples
