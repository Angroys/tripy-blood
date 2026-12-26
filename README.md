# tripy-blood: a port of the Python library tripy in Blood

tripy-blood is an independent port of part of the Python library [tripy](https://github.com/linuxlewis/tripy) 1.0.0 to [Blood](https://github.com/anomalyco/blood), called from Python. What the library is for: triangles for a polygon. Blood is pre-alpha, so keep the original installed.

Part of [Mac on Blood](https://github.com/Angroys/mac-on-blood) · [Similar libraries](https://github.com/Angroys/mac-on-blood/blob/main/libraries/topics/geo.md) · [Port](port.py) · [Tests and benchmarks](suite.py)

## What it covers

`earclip` and `calculate_total_area`

**Limits:** Same method and same order of triangles as the original, also where it gives up on a polygon that crosses itself. No NaN, infinity or whole numbers over 2^25. Compared on Python 3.11: newer versions add floats up in another way, which can change the last digit of the original.

## Use

You need Blood 0.0.23, Clang 16 or later and Python 3.11 or later. It is not on PyPI yet.

```sh
git clone https://github.com/Angroys/tripy-blood.git
cd tripy-blood
python3 run.py build
```

Then, from Python in that folder:

```python
import mor_ffi
port = mor_ffi.load("tripy")
```

## Tests

4 tests in Blood, and 324 cases with the same result as the original. The port refused 1 more cases, because it does not cover them.

To run them yourself, and the benchmarks too:

```sh
pip install -r requirements.txt   # the original
python3 run.py all
```

## Benchmarks

Processor time in milliseconds. Lower is better.

| Task | Python | Blood | Result |
| --- | ---: | ---: | --- |
| Polygon with 200 corners | 101 | 0.35 | 287 times faster |
| Polygon with 5 corners | 0.0256 | 0.00798 | 3.2 times faster |
| Area of 198 triangles | 0.296 | 0.218 | 1.4 times faster |

Linux x86_64, Python 3.11.2. [How it was measured](https://github.com/Angroys/mac-on-blood/blob/main/libraries/README.md#how-the-ports-were-measured)

## Questions

### Can tripy-blood replace the Python library tripy?

Only for the part it covers: `earclip` and `calculate_total_area`. Same method and same order of triangles as the original, also where it gives up on a polygon that crosses itself. No NaN, infinity or whole numbers over 2^25. Compared on Python 3.11: newer versions add floats up in another way, which can change the last digit of the original. For input it does not cover it stops with an error. You build it yourself, and importing tripy still loads the original.

### Is tripy-blood faster than tripy?

In the main task (Polygon with 200 corners) this project measured 101 ms for the original and 0.35 ms for the Blood version, which is 287 times faster. No measured task was slower.

### Does tripy-blood run on Linux and macOS?

It was built and tested on Linux x86-64 and on a Mac with Apple silicon. The speed was measured on Linux only. Windows was not tried.

## License

The original is under MIT, and its license text is in [LICENSE](LICENSE). The port keeps that license. This project is not affiliated with the original project.
