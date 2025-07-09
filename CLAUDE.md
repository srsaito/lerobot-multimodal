# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Overview

LeRobot is a state-of-the-art machine learning library for real-world robotics in PyTorch. It provides models, datasets, and tools for robotics research with a focus on imitation learning and reinforcement learning.

## Development Commands

### Installation and Setup
```bash
# Create and activate conda environment
conda create -y -n lerobot python=3.10 && conda activate lerobot

# Install basic package
pip install .

# Install with simulation environments
pip install ".[aloha, pusht, xarm]"

# Install with development dependencies
pip install ".[dev]"
```

### Training Commands
```bash
# Basic training with default configuration (Diffusion Policy on PushT)
python lerobot/scripts/train.py

# Train ACT policy on ALOHA environment
python lerobot/scripts/train.py policy=act env=aloha

# Train with custom parameters
python lerobot/scripts/train.py \
    policy=act \
    env=aloha \
    env.task=AlohaInsertion-v0 \
    dataset_repo_id=lerobot/aloha_sim_insertion_human \
    training.offline_steps=100000 \
    wandb.enable=true
```

### Evaluation Commands
```bash
# Evaluate pretrained model from hub
python lerobot/scripts/eval.py \
    -p lerobot/diffusion_pusht \
    eval.n_episodes=10 \
    eval.batch_size=10

# Evaluate local checkpoint
python lerobot/scripts/eval.py \
    -p outputs/train/2024-XX-XX/XX-XX-XX_env_policy_default/checkpoints/last/pretrained_model
```

### Dataset Commands
```bash
# Visualize dataset
python lerobot/scripts/visualize_dataset.py \
    --repo-id lerobot/pusht \
    --episode-index 0

# Push dataset to hub
python lerobot/scripts/push_dataset_to_hub.py \
    --raw-dir data/my_dataset_raw \
    --out-dir data \
    --repo-id lerobot/my_dataset \
    --raw-format aloha_hdf5
```

### Testing Commands
```bash
# Run all tests
pytest tests/

# Run specific test file
pytest tests/test_policies.py

# Run end-to-end tests
make test-end-to-end

# Run specific end-to-end test
make test-act-ete-train
make test-act-ete-eval
```

### Linting and Formatting
```bash
# Format code with ruff
ruff format .

# Check linting
ruff check .

# Fix linting issues
ruff check --fix .
```

## Architecture Overview

### Core Components

**Policies** (`lerobot/common/policies/`):
- **ACT** (`act/`): Action Chunking Transformer for bimanual manipulation
- **Diffusion** (`diffusion/`): Diffusion Policy for visuomotor control
- **TDMPC** (`tdmpc/`): Temporal Difference Model Predictive Control
- **VQ-BeT** (`vqbet/`): Vector Quantized Behavior Transformer

**Environments** (`lerobot/common/envs/`):
- Factory pattern for creating simulation environments
- Supports ALOHA, PushT, and XArm environments
- Integration with Gymnasium interface

**Datasets** (`lerobot/common/datasets/`):
- **LeRobotDataset**: Main dataset class with temporal indexing support
- **Video handling**: MP4 compression for efficient storage
- **Push to Hub**: Tools for converting and uploading datasets
- **Transforms**: Data augmentation and preprocessing

**Configuration** (`lerobot/configs/`):
- **Hydra-based**: Hierarchical configuration management
- **Environment configs**: Task-specific settings
- **Policy configs**: Model architecture parameters
- **default.yaml**: Base configuration combining env=pusht + policy=diffusion

### Key Design Patterns

**Factory Pattern**: Used for creating policies, environments, and datasets
**Protocol-based**: Policy implementations follow `PolicyProtocol` interface
**Hydra Configuration**: Composable configs enable easy experimentation
**Hub Integration**: Seamless dataset/model sharing via Hugging Face Hub

### Data Flow

1. **Datasets** load episodic data with temporal relationships via `delta_timestamps`
2. **Policies** process observations and output actions
3. **Environments** execute actions and return new observations
4. **Training loop** handles offline learning with optional online rollouts

## Important Files

- `lerobot/scripts/train.py`: Main training script
- `lerobot/scripts/eval.py`: Evaluation script
- `lerobot/configs/default.yaml`: Base configuration
- `lerobot/common/datasets/lerobot_dataset.py`: Core dataset implementation
- `lerobot/common/policies/factory.py`: Policy factory

## Development Notes

### Working with Policies
- Each policy has separate configuration and modeling files
- Use `make_policy()` factory function to instantiate policies
- Policies follow the `PolicyProtocol` interface

### Working with Datasets
- LeRobotDataset supports temporal indexing with `delta_timestamps`
- Videos are stored as MP4 for space efficiency
- Use `push_dataset_to_hub.py` to convert raw data formats

### Testing Strategy
- Unit tests in `tests/` directory
- End-to-end tests via Makefile targets
- Use small models/datasets for fast testing (see Makefile examples)

### Configuration Management
- Hydra enables composable configurations
- Override parameters via command line: `policy.dim_model=64`
- Use `hydra.run.dir` to specify output directory

### Performance Considerations
- Use `use_amp=true` for mixed precision training
- Adjust `training.batch_size` and `training.num_workers` based on hardware
- Enable image transforms for data augmentation: `training.image_transforms.enable=true`