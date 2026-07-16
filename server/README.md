# Server: the local voice backend

A server-only [xiaozhi-esp32-server](https://github.com/xinnan-tech/xiaozhi-esp32-server)
stack. The pipeline is:

```
device mic -> SileroVAD -> SherpaASR (SenseVoice) -> your LLM -> openedai-speech (Piper) -> device speaker
                (local, CPU)     (local, CPU)        (your box)      (local, CPU)
```

Only the LLM call leaves the box, and it goes to a machine you own. No MySQL, no
Redis, no Java console: this runs in **FILE MODE**, where `data/.config.yaml` is
the single source of truth.

## Bring-up

```bash
# 1. Create your real config from the template.
mkdir -p data
cp .config.yaml.example data/.config.yaml

# 2. Edit data/.config.yaml and fill in the placeholders:
#      server.websocket / vision_explain -> your server's LAN IP
#      LLM.LocalLLM.base_url  -> your OpenAI-compatible endpoint (must end in /v1)
#      LLM.LocalLLM.model_name -> the id your endpoint serves
#      LLM.LocalLLM.api_key   -> your key (vLLM needs a real one; Ollama accepts anything)

# 3. Start it.
docker compose up -d
```

The real `data/.config.yaml` is gitignored on purpose (it holds your key). Keep
it that way.

First boot pulls the local VAD/ASR models and the Piper TTS voices, so the host
needs internet access once. After that the only outbound call is to your LLM.

## Validate each step before the next

Do not skip these. Each proves one hop of the pipeline so a failure is easy to
place.

**1. Your LLM endpoint answers.** Before touching the voice stack, confirm the
model id and that the key works:

```bash
curl -H "Authorization: Bearer YOUR_LLM_API_KEY" http://YOUR_LLM_HOST:8000/v1/models
```

Set `model_name` in the config to exactly the id this returns.

**2. The containers are healthy.**

```bash
docker compose ps
docker compose logs -f xiaozhi-server
```

You want to see the selected modules load (SileroVAD, SherpaASR, your LLM,
OpenAITTS) with no tracebacks. A missing model triggers a one-time download; let
it finish.

**3. TTS works locally.** openedai-speech is reachable in-network only. From the
xiaozhi container:

```bash
docker compose exec xiaozhi-server \
  curl -s http://openedai-speech:8000/v1/audio/speech \
  -H "Content-Type: application/json" \
  -d '{"model":"tts-1","voice":"alloy","input":"self hosted and working"}' \
  -o /tmp/test.wav && echo "wrote /tmp/test.wav"
```

A non-empty WAV means the TTS hop is good.

**4. The device connects.** Power on the flashed AIPI Lite. In the server logs
you should see it register and open the voice websocket. Say the wake word
("Hi ESP"), then a question. You should hear an English reply.

## Notes on the choices

- **`Intent: nointent`** is the most reliable English behavior. The alternative,
  `function_call`, enables built-in music/volume/exit intents but ships with
  Chinese-language tool schemas, which make a general model reply in Chinese.
  Unless you translate those schemas, keep `nointent`.
- **EdgeTTS is deliberately not selected.** It silently posts your text to
  Microsoft. Piper (via openedai-speech) keeps TTS local.
- **ASR model** is SenseVoice int8, which covers en/zh/ja/ko/yue and runs fine on
  a modest CPU. It is the low-power-board model, so your server will not sweat it.

See [`.config.yaml.example`](.config.yaml.example) for the fully annotated
config, including which upstream source file each key was verified against.
