## llama-server

```bash
./build/bin/llama-server \
  -m $QWEN_GGUF \
  --port 8080 \
  --host 127.0.0.1 \
  --ctx-size 32768 \
  -ngl 999 \
  --jinja \
  --flash-attn on
```

## pi

```bash
pi
```

### Useful flags

| Flag | Purpose |
|------|---------|
| `--temp 0.2` | Lower temperature for more deterministic tool calls |
| `--ctx-size N` | Context window size (model supports up to 131072) |
| `-ngl auto` | Auto-detect GPU layers instead of forcing all |
| `--log-file server.log` | Log to file |
| `--log-timestamps` | Add timestamps to log output |
| `--chat-template-file FILE` | Override the model's embedded chat template |
| `-ts 0.5,0.5` | Split model evenly across both GPUs |

## Build

```bash
cmake -B build -DGGML_CUDA=ON
cmake --build build --config Release -j 8
```

## Convert and quantize a new model

```bash
pip install -r requirements/requirements-convert_hf_to_gguf.txt
python3 convert_hf_to_gguf.py /path/to/model --outfile model-f16.gguf --outtype f16
./build/bin/llama-quantize model-f16.gguf model-Q6_K.gguf Q6_K
```
