# Guarder evidence for TEN-framework/ten-framework#2449

Tested commit: 9724ec9b3 (branch feat/yoob-asr-tts), image ghcr.io/ten-framework/ten_agent_build:0.7.14, live Yoob API.

- `yoob_guarder_results.png`: per-test results and summaries of `task asr-guarder-test EXTENSION=yoob_asr_python`, `task tts-guarder-test EXTENSION=yoob_tts_python` and `task tts-guarder-test EXTENSION=yoob_tts_python -- -k test_sequential_requests_ttfb`.
- `yoob_tts_guarder_output.pcm`: the dump of request 1 from `test_interleaved_requests` in that TTS guarder run. Raw PCM, 48000 Hz, 16-bit signed little-endian, mono, 19.98 s.
