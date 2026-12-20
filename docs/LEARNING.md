# Learning notes: raspberry_alexa_sense

A small home-IoT side project: a Raspberry Pi reads a DHT22 temperature/humidity sensor and answers "Alexa, ask Raspberry…" through a Flask-Ask web service exposed with ngrok. After reading this you'll understand the whole path from a spoken question to a GPIO read and back, and the traps on each hop.

## Concept map

```mermaid
flowchart LR
  U[You: 'Alexa, ask ...'] --> A[Alexa cloud<br/>intent: TemperatureIntent]
  A -- HTTPS POST JSON --> N[ngrok tunnel<br/>public URL → :5000]
  N --> F[Flask + Flask-Ask<br/>@ask.intent]
  F --> S[ht_sensors.py<br/>DHT22 on GPIO4]
  F --> T[templates.yaml<br/>speech text]
  F -- statement JSON --> A
```

- **Voice interface (intents → handlers)**: [`src/app.py`](../src/app.py#L12-L29). `@ask.launch` for "open the skill", `@ask.intent("TemperatureIntent")` and `("HumidityIntent")` for questions.
- **Speech templates**: [`src/templates.yaml`](../src/templates.yaml), loaded by Flask-Ask's YAML Jinja loader.
- **Sensor driver**: [`src/ht_sensors.py`](../src/ht_sensors.py#L1-L12). `adafruit_dht.DHT22(board.D4)` via Adafruit Blinka.
- **Exposing a local server**: [`scripts/server_startup.sh`](../scripts/server_startup.sh) runs `ngrok http 5000` (Flask's default port).
- **Startup glue**: [`startup.sh`](../startup.sh), [`scripts/alexa_startup.sh`](../scripts/alexa_startup.sh).
- **Not in the repo**: the skill's interaction model (invocation name, sample utterances) lives in the Alexa developer console. The README marks it "Under Construction".

## Flashcards

<details>
<summary><b>Q:</b> What is an <i>intent</i>, and where are this skill's intents defined?</summary>

**A:** An intent is the action Alexa recognised from what you said ("what's the temperature" → `TemperatureIntent`). Alexa's cloud does the speech recognition and sends your server only the intent name (plus slots) as JSON. Handlers are in `src/app.py` (`@ask.intent("TemperatureIntent")`); the utterances that map to them are configured in the Alexa console, not in this repo.
</details>

<details>
<summary><b>Q:</b> <code>statement()</code> vs <code>question()</code> in Flask-Ask?</summary>

**A:** `statement` speaks and **ends** the session; `question` speaks and keeps the mic open for a follow-up. Every handler here returns `statement`, including `@ask.launch`. So "Alexa, open …" greets you and closes: you can't follow up with "what's the temperature?" in the same session. `question` and `session` are imported but unused.
</details>

<details>
<summary><b>Q:</b> Why is ngrok needed at all?</summary>

**A:** Alexa calls your skill's endpoint over the public internet and requires **HTTPS** with a trusted certificate. A Pi on home Wi-Fi has neither a public address nor a cert. `ngrok http 5000` gives a public HTTPS URL that tunnels to Flask on `localhost:5000`. Downside: the free URL changes on restart, so the console endpoint must be updated.
</details>

<details>
<summary><b>Q:</b> How does Flask-Ask know a request really came from Amazon?</summary>

**A:** With `ASK_VERIFY_REQUESTS` (default `True` in Flask-Ask 0.9.8) it checks the request's signature against Amazon's signing certificate, and can check the timestamp against replay. This repo keeps the default. Never turn it off on a public tunnel, or anyone with the ngrok URL can call your skill. (Flask-Ask `core.py`, `init_app` docstring.)
</details>

<details>
<summary><b>Q:</b> Where does <code>render_template('temperature', temperature=temp)</code> get its text?</summary>

**A:** Not from a `templates/` folder. `Ask.init_app` adds a `YamlLoader` for `templates.yaml` next to the app (`app.root_path`), so the key `temperature` maps to the Jinja string `It is {{ temperature }} degrees…`. Move `app.py` without the YAML and every handler fails.
</details>

<details>
<summary><b>Q:</b> What does the DHT22 actually send, and why is it fiddly to read on Linux?</summary>

**A:** A single-wire, timing-encoded protocol: after a start pulse the sensor sends 40 bits (16 humidity, 16 temperature, 8 checksum) where the length of each high pulse encodes 0 or 1 (tens of microseconds). Linux isn't real-time, so a read can miss pulses. The Adafruit library then raises `RuntimeError` ("Checksum did not validate. Try again.").
</details>

<details>
<summary><b>Q:</b> What breaks if a DHT22 read fails while Alexa is waiting?</summary>

**A:** `sense.get_temperature()` lets the `RuntimeError` escape the intent handler, Flask returns HTTP 500, and Alexa tells the user there was a problem with the skill's response. Fix: retry a few times, then fall back to the last good reading or a polite "I couldn't read the sensor".
</details>

<details>
<summary><b>Q:</b> Why is it fine to read <code>.temperature</code> and then <code>.humidity</code> back to back?</summary>

**A:** In `adafruit-circuitpython-dht` 3.5.1, `measure()` only talks to the sensor if more than 2 s passed since the last read (the datasheet's minimum interval). Otherwise it returns the cached values. So both properties come from the same measurement.
</details>

<details>
<summary><b>Q:</b> Spot the problem in <code>ht_sensors.py</code>'s <code>__main__</code> loop.</summary>

**A:** It's a **busy-wait**: `while True: if time.time() - start_time > period:` spins a CPU core at 100% between readings. `time.sleep(period)` does the same job for free. Also `time.time()` can jump (NTP); `time.monotonic()` is the right clock for intervals.
</details>

<details>
<summary><b>Q:</b> <code>requirements.txt</code> pins <code>board==1.0</code>. What is that package?</summary>

**A:** On PyPI, `board` 1.0 is "Standard Board mechanism for Dojo tasks", an unrelated board-game helper that installs a top-level `board.py`. Blinka provides its own `board` module (the one with `board.D4`). Installing both can make `import board` pick the wrong one. Drop that line; `Adafruit_Blinka` is enough. Likewise `adafruit_dht==1.4.0` is the older, deprecated `Adafruit_Python_DHT` C library, not needed alongside the CircuitPython one.
</details>

<details>
<summary><b>Q:</b> You run <code>./startup.sh</code>. Does ngrok start?</summary>

**A:** No, for two reasons. (1) The scripts are committed without the execute bit (`100644`), so `./scripts/…` fails with "Permission denied". (2) Even when executable, `startup.sh` runs the Flask app in the **foreground**; the next line (`ngrok`) only runs after Flask exits. Fix: background the first (`&`), or better, two systemd services. Also `alexa_startup.sh` points to `~/Embedded/DHT/app.py`, not this repo's `src/app.py`.
</details>

<details>
<summary><b>Q:</b> What unit does Alexa say, and why is that a UX bug?</summary>

**A:** The DHT library returns **°C** and humidity in **%RH**. The template says "It is 23.4 degrees", with no unit, which a US-locale user will hear as Fahrenheit. Name the unit in the template, or convert based on the device's locale.
</details>

<details>
<summary><b>Q (embedded interview):</b> Why might a GPIO-bit-banged sensor read fail on a Pi but not on an Arduino?</summary>

**A:** The Arduino runs your loop alone, so microsecond timing is deterministic. The Pi runs Linux: the scheduler can preempt the reading thread mid-packet. Answers interviewers like: use a kernel driver (e.g. the `dht11` device-tree overlay, which supports DHT22), hardware timers/DMA, or offload to a microcontroller and talk to it over I²C/UART.
</details>

<details>
<summary><b>Q (system design interview):</b> How would you make "ask the room temperature" fast and robust?</summary>

**A:** Decouple reading from answering: a background loop samples every 30–60 s with retries and stores the last good value plus timestamp. The voice handler only reads that cache, so it answers instantly even if the sensor glitches, and can say "as of two minutes ago". Add a stable public endpoint (reverse proxy or tunnel with a fixed name) instead of a rotating URL.
</details>

## Try it yourself

1. **Name the unit.** Change the templates to say "degrees Celsius" and round to one decimal.
   <details><summary>Hint</summary>Jinja filter: <code>{{ temperature | round(1) }}</code>.</details>
2. **Retry the sensor.** Make `get_temperature()` retry 3 times on `RuntimeError`.
   <details><summary>Hint</summary>The library caches for 2 s, so sleep a bit over 2 s between retries.</details>
3. **Keep the session open.** Have `@ask.launch` return a `question("What would you like to know?")`.
   <details><summary>Hint</summary>Add a <code>.reprompt(...)</code> for when the user stays silent.</details>
4. **Cache readings.** Sample in a background thread every 60 s and answer from the cache.
   <details><summary>Hint</summary><code>threading.Thread(target=loop, daemon=True).start()</code> before <code>app.run()</code>; keep the last value and its <code>time.monotonic()</code>.</details>
5. **Port to the official SDK.** Flask-Ask hasn't had a release since 0.9.8; rewrite the two handlers with the Alexa Skills Kit SDK for Python.
   <details><summary>Hint</summary>Look at <code>ask-sdk-core</code> request handlers and <code>flask-ask-sdk</code> for hosting on Flask.</details>

## Go deeper

- Amazon: Alexa Skills Kit docs, "Create the Interaction Model for Your Skill" and "Host a Custom Skill as a Web Service" (request signature verification)
- [Flask-Ask documentation](https://flask-ask.readthedocs.io/)
- Adafruit Learning System: "DHT Humidity Sensing on Raspberry Pi or Beaglebone Black with GPIO" and the [Adafruit CircuitPython DHT](https://github.com/adafruit/Adafruit_CircuitPython_DHT) library
- Aosong DHT22 / AM2302 datasheet (single-bus timing and checksum)
- [ngrok documentation](https://ngrok.com/docs)
