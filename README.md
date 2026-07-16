# AIPI Lite, self-hosted

Take a cheap "AIPI Lite" pocket AI gadget (and other rebadged xiaozhi ESP32
devices) fully off the vendor cloud and run it on your own hardware.

The AIPI Lite is a rebadged [xiaozhi-esp32](https://github.com/78/xiaozhi-esp32)
device: standard reference hardware and open firmware, pointed at a vendor cloud
backend. This repo does two things:

1. **Firmware** rebuilt from the upstream source with an English UI, an English
   wake word, and its OTA/activation pointed at your server instead of the cloud.
2. **Server** you run yourself: a small Docker stack where voice activity
   detection, speech-to-text, and text-to-speech all run locally on CPU, and only
   the language model call goes to a box you own.

The result is a voice assistant with no vendor cloud, no subscription, and no
telemetry. Nothing leaves your network except the LLM call, which goes to your
own machine.

There is a full write-up of how and why here:
https://heretik.io/aipi-lite-local-voice-assistant/

## What you need

- An AIPI Lite, or another xiaozhi-esp32 device on the ESP32-S3 (16MB flash, 8MB
  octal PSRAM, ES8311 codec). The AIPI Lite is one of several rebrands of this
  reference design.
- A USB-C cable and a computer to flash it.
- A machine to run the server (a mini-PC or NAS is plenty; the local models are
  CPU-only and light).
- An OpenAI-compatible LLM endpoint you control (vLLM, Ollama, llama.cpp server,
  LM Studio, etc.). Everything else in the pipeline is local.

## The path

1. **Back up the stock firmware first.** See [`firmware/README.md`](firmware/README.md).
   Do this before you flash anything, so you can always return the device to how
   it shipped.
2. **Build and flash** the English/self-host firmware ([`firmware/`](firmware/)).
3. **Stand up the server** ([`server/`](server/)) and point the device at it.
4. **Validate each step** before moving on, the server README has the exact
   checks.

## Layout

```
firmware/   ESP-IDF sdkconfig overrides + flashing/backup guide
server/     docker compose stack + config example + bring-up/validation guide
```

## Secret handling

No keys or private addresses are in this repo. The server's real config
(`server/data/.config.yaml`) holds your LLM key and is gitignored; you create it
by copying [`server/.config.yaml.example`](server/.config.yaml.example) and
filling in the placeholders. Every address in this repo is a `YOUR_..._IP`
placeholder for a machine on your own LAN.

## Credits

This is glue and configuration on top of other people's work:

- [78/xiaozhi-esp32](https://github.com/78/xiaozhi-esp32) - the device firmware.
- [xinnan-tech/xiaozhi-esp32-server](https://github.com/xinnan-tech/xiaozhi-esp32-server) - the self-hostable server.
- [matatonic/openedai-speech](https://github.com/matatonic/openedai-speech) - the local OpenAI-compatible TTS.
- Silero VAD and Sherpa-ONNX SenseVoice for local VAD and ASR.

## License

MIT. See [LICENSE](LICENSE).
