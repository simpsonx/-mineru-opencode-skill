---
name: mineru
description: "**MANDATORY** PDF/document extraction & parsing tool (v3.3.1). ANY PDF, image, docx, pptx, xlsx file that needs reading/extracting/converting → use this skill. Do NOT use any other Python library (PyMuPDF, pdfplumber, pdfminer, etc.) for PDF extraction. Triggers: 'pdf', 'read pdf', 'parse pdf', 'extract pdf', 'pdf to text', 'pdf to markdown', 'pdf to md', 'convert pdf', 'OCR', 'document parsing', 'extract text', 'mineru', 'hybrid-engine', 'pipeline'."
---

# MinerU - PDF Document Parsing Tool (**MANDATORY** for ALL document input)

## ⚡ Mandatory Rule

**ANY** task involving reading, parsing, extracting, or converting content from a PDF, image, or Office document **MUST** use this skill. Do NOT fall back to other Python PDF libraries (PyMuPDF, pdfplumber, pdfminer, PyPDF2, etc.). MinerU is the designated tool for ALL document input processing.

## Backend Decision Rules (Agent MUST follow)

| Situation | Backend | Effort | Why |
|---|---|---|---|
| **Multi-page PDF (3+ pages)** | `hybrid-engine` | `high` | Best accuracy for complex layouts, tables, formulas. VLM analysis helps. |
| **Single-page PDF or ≤2 pages** | `hybrid-engine` | `medium` | Lighter, no VLM image analysis (not needed for short docs). Avoids OOM on GTX 1080 Ti. |
| **Image/JPG/PNG/BMP/TIFF** | `hybrid-engine` | `medium` | Image is already a single visual — no need for VLM two-step extraction. `--effort high` triggers batch_two_step_extract which can CUDA OOM and **hang** on 11GB VRAM. |
| **hybrid-engine fails or crashes** | `pipeline` | — | Lighter fallback, no VLM |
| **User explicitly says "pipeline"** | `pipeline` | — | User override |

### CRITICAL: Why `--effort high` on images can hang

When you pass a JPG to `hybrid-engine --effort high`:
1. The JPG is converted to a single-page PDF internally
2. `--effort high` triggers `batch_two_step_extract()` — two full VLM passes on every page
3. `image_analysis=True` (effort high forces it on) — VLM tries to analyze the entire image as a chart/figure
4. Medical images (pathology slides, CT scans) can be 4000×3000+ pixels at 200 DPI
5. GTX 1080 Ti has only **11GB VRAM** — the VLM model + pipeline + large image easily triggers CUDA OOM
6. **CUDA OOM in PyTorch often hangs the process indefinitely rather than crashing cleanly**

**Always use `--effort medium` for images/JPGs.** The `medium` effort disables VLM image analysis and uses a single-pass layout-guided pipeline.

### Timeout Rule (MANDATORY)

Every `conda run mineru ...` command MUST include a timeout. The `bash` tool's default 120s timeout applies to the shell but does NOT propagate to the conda child process. Use:

```powershell
# Wrap with timeout — if mineru hangs, the agent won't wait forever
$env:MINERU_MODEL_SOURCE = "modelscope"
Start-Process -NoNewWindow -Wait "D:\ENV\conda2\Scripts\conda.exe" -ArgumentList "run -n mineru mineru -p ""file.jpg"" -o ""output"" -b hybrid-engine --effort medium" | Wait-Process -Timeout 300
if ($LASTEXITCODE -eq -1) { Write-Error "mineru timed out after 300s" }
```

Alternatively, use OpenCode's `bash` tool with `timeout` parameter (minimum 300s for images, 600s for PDFs).

### NEVER rules (REINFORCED)

- **NEVER** use `--effort high` on a JPG/PNG/BMP/TIFF image — forces VLM two-step extraction that hangs on 11GB VRAM
- **NEVER** run conda without a timeout wrapper — conda child processes survive bash timeout
- **ALWAYS** use `--effort medium` as max for image inputs

## Environment

- **Conda env**: `mineru` (at `D:\ENV\conda2\envs\mineru`)
- **Conda executable**: `D:\ENV\conda2\Scripts\conda.exe`
- **MinerU version**: 3.3.1
- **Python**: 3.12.13
- **PyTorch**: 2.6.0+cu124 (CUDA enabled)
- **GPU**: NVIDIA GeForce GTX 1080 Ti (11GB VRAM)
- **Model source**: ModelScope (for China network, huggingface.co blocked)

### ⚡ Important: Set Model Source for China Network

Before running MinerU, always set `MINERU_MODEL_SOURCE=modelscope` to download models from ModelScope (modelscope.cn) instead of HuggingFace (blocked in China):

```powershell
$env:MINERU_MODEL_SOURCE = "modelscope"
& "D:\ENV\conda2\Scripts\conda.exe" run -n mineru mineru -p "path/to/file.pdf" -o "output/dir" -b hybrid-engine --effort high
```

## Quick Usage

### ✅ [PDF 3+ pages] hybrid-engine --effort high (best accuracy):

```powershell
$env:MINERU_MODEL_SOURCE = "modelscope"
& "D:\ENV\conda2\Scripts\conda.exe" run -n mineru mineru -p "path/to/file.pdf" -o "output/dir" -b hybrid-engine --effort high
```

### ✅ [PDF ≤2 pages or Single image JPG/PNG] hybrid-engine --effort medium (prevents CUDA OOM hang):

```powershell
$env:MINERU_MODEL_SOURCE = "modelscope"
& "D:\ENV\conda2\Scripts\conda.exe" run -n mineru mineru -p "path/to/image.jpg" -o "output/dir" -b hybrid-engine --effort medium
```

### ✅ [JPG/PNG quick OCR] pipeline backend (fastest for pure image OCR):

```powershell
$env:MINERU_MODEL_SOURCE = "modelscope"
& "D:\ENV\conda2\Scripts\conda.exe" run -n mineru mineru -p "path/to/image.jpg" -o "output/dir" -b pipeline -l ch
```

### For Chinese doc PDFs, add language hint (pipeline backend only — hybrid-engine auto-detects):

```powershell
$env:MINERU_MODEL_SOURCE = "modelscope"
& "D:\ENV\conda2\Scripts\conda.exe" run -n mineru mineru -p "doc.pdf" -o "output" -b pipeline -l ch
```

### Parse specific page range:

```powershell
$env:MINERU_MODEL_SOURCE = "modelscope"
& "D:\ENV\conda2\Scripts\conda.exe" run -n mineru mineru -p "file.pdf" -o "output" -b hybrid-engine --effort high -s 0 -e 10
```

### ⚠️ Fallback: pipeline (if hybrid-engine fails or user explicitly requests)

```powershell
$env:MINERU_MODEL_SOURCE = "modelscope"
& "D:\ENV\conda2\Scripts\conda.exe" run -n mineru mineru -p "path/to/file.pdf" -o "output/dir" -b pipeline
```

## Backend Overview

| Backend | When to Use |
|---------|-------------|
| `hybrid-engine --effort high` | **Multi-page PDFs (3+ pages)** with complex layouts, tables, formulas. Combines OCR + layout + table + formula + VLM. |
| `hybrid-engine --effort medium` | **Short PDFs (≤2 pages) and ALL images (JPG/PNG/BMP/TIFF).** Layout-guided, no VLM image analysis. **Prevents CUDA OOM hang on 11GB VRAM.** |
| `pipeline` | **FALLBACK or quick image OCR.** Faster, no VLM. Good for pure image-to-text. |
| `vlm-engine` | Alternative high-accuracy VLM backend (local) |
| `hybrid-http-client` | Remote VLM via OpenAI-compatible API |
| `vlm-http-client` | VLM via remote server |

## Server Mode

### Start FastAPI server:

```powershell
$env:MINERU_MODEL_SOURCE = "modelscope"
& "D:\ENV\conda2\Scripts\conda.exe" run -n mineru mineru-api
```

### Start Gradio web UI:

```powershell
$env:MINERU_MODEL_SOURCE = "modelscope"
& "D:\ENV\conda2\Scripts\conda.exe" run -n mineru mineru-gradio
```

### Start OpenAI-compatible server:

```powershell
$env:MINERU_MODEL_SOURCE = "modelscope"
& "D:\ENV\conda2\Scripts\conda.exe" run -n mineru mineru-openai-server
```

## Available CLI Tools

| Command | Purpose |
|---------|---------|
| `mineru` | PDF/document parsing |
| `mineru-api` | FastAPI REST server |
| `mineru-gradio` | Gradio web interface |
| `mineru-openai-server` | OpenAI-compatible API server |
| `mineru-lmdeploy-server` | LMDeploy inference server |
| `mineru-vllm-server` | VLLM inference server |
| `mineru-router` | Request router |
| `mineru-models-download` | Download model weights |

## Hybrid-Engine (Hyperengine) Details

The "hyperengine" backend (referred to as `hybrid-engine` in CLI) is MinerU's next-generation parsing solution. It combines OCR, layout analysis, table recognition, formula recognition, and VLM-based understanding for high-accuracy document parsing.

- **Effort levels determine VLM behavior:**
  - `high`: `batch_two_step_extract()` — two full VLM passes per page, `image_analysis=True`. **Only for multi-page PDFs.**
  - `medium`: `batch_extract_with_layout()` — single VLM pass guided by layout model, `image_analysis=False`. **Use for images and short PDFs.**
- GPU accelerated — GTX 1080 Ti handles ~15 pages in ~10 minutes (effort high)
- For single images or short docs, `--effort medium` is 2-5× faster and avoids CUDA OOM

## Supported Input Formats

- PDF (`.pdf`)
- Images (`.jpg`, `.png`, `.bmp`, `.tiff`)
- Word documents (`.docx`)
- PowerPoint (`.pptx`)
- Excel (`.xlsx`)

## Important Notes

- **GPU acceleration**: Automatic with CUDA PyTorch (currently enabled: GTX 1080 Ti, 11GB VRAM)
- **Model source**: Always set `$env:MINERU_MODEL_SOURCE = "modelscope"` before running (HuggingFace blocked in China)
- First run downloads model weights (~2.15GB VLM + ~1.5GB pipeline models) automatically
- Models are cached in `~/.cache/modelscope/hub/models/OpenDataLab/`
- Windows symlink warnings are benign (as long as processing works)
- For Chinese docs, `-l ch` only works with **pipeline** backend. Hybrid-engine auto-detects language.
- hybrid-engine with GPU: ~10 minutes for 15-page PDF (vs ~1hr on CPU)
- GPU batch_size is auto-detected based on available VRAM
- **For images/JPGs**: `--effort medium` is 2-5× faster than `--effort high` and avoids CUDA OOM
- **If hybrid-engine hangs (process frozen, no output)**: most likely CUDA OOM on GTX 1080 Ti (11GB). Kill the process, switch to `--effort medium` or `pipeline`.
- **ALWAYS add a timeout** to conda run commands — the conda child process outlives bash's timeout
