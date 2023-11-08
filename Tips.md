These tips below are taken directly from [stable-ts](https://github.com/jianfch/stable-ts) repository and you can set it in the raw parameter setting:
- do not disable word timestamps with `word_timestamps=False` for reliable segment timestamps
- use `--vad True` for more accurate non-speech detection
- use `--demucs True` to isolate vocals with [Demucs](https://github.com/facebookresearch/demucs); it is also effective at isolating vocals even if there is no music
- use `--demucs True` and `--vad True` for music
- `--dq True` for usage without faster whisper to enable dynamic quantization for inference on CPU
- enable `visualize_suppression` to visualize the differences between non-VAD and VAD options
- if the non-speech/silence seems to be detected but the starting timestamps do not reflect that, then try to set `--min_word_dur 0`
- Refining result is a great alternative to silence suppression (e.g. if VAD isn't effective)