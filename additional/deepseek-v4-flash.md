# deepseek-v4-flash

## Common Failures When Using minerU

1. **No timeout on conda run → agent hangs forever**
   - The agent calls `conda run -n mineru mineru -p "file.jpg" ...` without a timeout wrapper
   - If minerU hangs (CUDA OOM), the conda child process survives the bash 120s timeout
   - Agent waits indefinitely with no output

2. **Uses `--effort high` for JPG/PNG images** 
   - SKILL's old default said "always prefer `--effort high`"
   - On GTX 1080 Ti (11GB VRAM), this triggers CUDA OOM → process hangs
   - Agent does not detect the hang because no timeout was set

3. **Does not check whether input is PDF or image**
   - Agent treats all inputs the same way (always `hybrid-engine --effort high`)
   - Images only need `--effort medium` or `pipeline`, never `--effort high`

4. **Does not add `-l ch` for Chinese docs**
   - When using `pipeline` backend for Chinese image OCR, `-l ch` significantly improves accuracy
   - Agent often omits the language flag

5. **Uses `& "D:\ENV\conda2\Scripts\conda.exe" run -n mineru mineru ...` which fails with file-lock errors on concurrent runs**
   - `conda run` on Windows has a race condition on the temp file
   - Multiple parallel calls fail with "The process cannot access the file because it is being used by another process"

## Forced Actions

### Always add timeout to conda calls:

```powershell
$env:MINERU_MODEL_SOURCE = "modelscope"
Start-Process -NoNewWindow -Wait "D:\ENV\conda2\Scripts\conda.exe" -ArgumentList "run -n mineru mineru -p ""$filePath"" -o ""$outputDir"" -b hybrid-engine --effort medium" | Wait-Process -Timeout 300
if ($LASTEXITCODE -eq -1) { throw "mineru timed out (300s) - likely CUDA OOM" }
```

### Always check file extension before choosing backend:

- `.jpg`, `.jpeg`, `.png`, `.bmp`, `.tiff`, `.tif` → `--effort medium` (never high)
- `.pdf` with 1-2 pages → `--effort medium`
- `.pdf` with 3+ pages → `--effort high`

### For concurrent calls, serialize or use a lock:

```powershell
# Use a named mutex to serialize conda calls
$mutex = New-Object System.Threading.Mutex($false, "Global\mineru-conda-lock")
$mutex.WaitOne(600000) | Out-Null
try { & "D:\ENV\conda2\Scripts\conda.exe" run -n mineru mineru ... }
finally { $mutex.ReleaseMutex() }
```

## Pre-completion Check

- [ ] Did I set `$env:MINERU_MODEL_SOURCE = "modelscope"`?
- [ ] Did I check the input file extension to choose the right effort level?
- [ ] Did I add a timeout to the command (at least 300s for images, 600s for PDFs)?
- [ ] Did I handle the "conda process can't access file" error gracefully?
- [ ] For images: am I using `--effort medium` (not `--effort high`)?
- [ ] For pipeline backend on Chinese docs: did I add `-l ch`?
