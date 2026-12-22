# LifeSync AI

A recommendation prototype for AMD Slingshot 2026. The idea is to bring movies, events, fashion and travel into one dashboard. The current Python demo covers movies and events.

## Run the demo

From the repository root with Python 3 installed, run

```sh
python app.py
```

The script uses only the Python standard library. You can skip `requirements.txt` for this demo. The [HTML interface](index.html) and [stylesheet](style.css) are separate from the command-line example.

## How the recommendations work

[app.py](app.py) reads a sample profile from Vadodara and checks its interests against two rules.

| Interest | Example result |
| --- | --- |
| Sci-Fi | Project Hail Mary |
| Tech | AMD AI Hackathon in Vadodara |

Remove `Tech` from the sample interests and run the script again. The movie remains and the event disappears.

## Hardware and measurement

The script simulates AMD Ryzen AI. It prints a hardware label without detecting an NPU. The 99% movie match is a fixed example, and the timer measures Python code. Neither value is a model benchmark.

Future work includes connecting the interface to the recommendation engine, testing a trained model on AMD hardware and measuring latency against a CPU baseline.
