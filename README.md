# MinerU OpenCode Skill

PDF/document extraction & parsing skill for [OpenCode](https://opencode.ai/). Designated tool for ALL document input processing (PDF, image, docx, pptx, xlsx).

## Dependencies

This skill requires:

- **MinerU core** with `hybrid-engine` backend (GPU-accelerated document parsing)
- **mem0sql** database (memory/context storage)

## Environment

- Conda env: `mineru` (Python 3.12 + PyTorch 2.6 CUDA)
- GPU: NVIDIA GTX 1080 Ti (11GB VRAM)
- Model source: ModelScope (China network, HuggingFace blocked)

## Usage

Install the skill into your OpenCode skills directory, then trigger with PDF/image/document tasks.

## Files

- `SKILL.md` - Main skill definition (agent instructions, backend rules, CLI reference)
- `additional/deepseek-v4-flash.md` - Extended reference for DeepSeek V4 Flash model integration
