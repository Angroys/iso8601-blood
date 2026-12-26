# iso8601-blood: a port of the Python library iso8601 in Blood

iso8601-blood is an independent port of part of the Python library [iso8601](https://github.com/micktwomey/pyiso8601) 2.1.0 to [Blood](https://github.com/anomalyco/blood), called from Python. What the library is for: read ISO 8601 dates and times. Blood is pre-alpha, so keep the original installed.

Part of [Mac on Blood](https://github.com/Angroys/mac-on-blood) · [Similar libraries](https://github.com/Angroys/mac-on-blood/blob/main/libraries/topics/dates.md) · [Port](port.py) · [Tests and benchmarks](suite.py)

## What it covers

The whole library: `parse_date` with `default_timezone`, `is_iso8601`, `FixedOffset`, `UTC` and `ParseError`

**Limits:** Python's own `datetime` checks the ranges of the values and builds the result, as in the original.

## Use

You need Blood 0.0.23, Clang 16 or later and Python 3.11 or later. It is not on PyPI yet.

```sh
git clone https://github.com/Angroys/iso8601-blood.git
cd iso8601-blood
python3 run.py build
```

Then, from Python in that folder:

```python
import mor_ffi
port = mor_ffi.load("iso8601")
```

## Tests

4 tests in Blood, and 2610 cases with the same result as the original.

To run them yourself, and the benchmarks too:

```sh
pip install -r requirements.txt   # the original
python3 run.py all
```

## Benchmarks

Processor time in milliseconds. Lower is better.

| Task | Python | Blood | Result |
| --- | ---: | ---: | --- |
| Read 500 times in UTC | 3.18 | 1.51 | 2.1 times faster |
| Read 500 times with a fraction and an offset | 4.96 | 2.61 | 1.9 times faster |
| Read 500 dates | 2.43 | 1.36 | 1.8 times faster |
| Check 500 texts | 0.997 | 0.766 | 1.3 times faster |

Linux x86_64, Python 3.11.2. [How it was measured](https://github.com/Angroys/mac-on-blood/blob/main/libraries/README.md#how-the-ports-were-measured)

## Questions

### Can iso8601-blood replace the Python library iso8601?

Only for the part it covers: The whole library: `parse_date` with `default_timezone`, `is_iso8601`, `FixedOffset`, `UTC` and `ParseError`. Python's own `datetime` checks the ranges of the values and builds the result, as in the original. For input it does not cover it stops with an error. You build it yourself, and importing iso8601 still loads the original.

### Is iso8601-blood faster than iso8601?

In the main task (Read 500 times in UTC) this project measured 3.18 ms for the original and 1.51 ms for the Blood version, which is 2.1 times faster. No measured task was slower.

### Does iso8601-blood run on Linux and macOS?

It was built and tested on Linux x86-64 and on a Mac with Apple silicon. The speed was measured on Linux only. Windows was not tried.

## License

The original is under MIT, and its license text is in [LICENSE](LICENSE). The port keeps that license. This project is not affiliated with the original project.
