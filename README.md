## check_last_x_hours_txt
![coverage](https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fraw.githubusercontent.com%2Ffcasalen%2Fcheck_last_x_hours_txt%2Frefs%2Fheads%2Fmain%2Fcoverage_state.json&query=%24.totals.percent_covered_display&suffix=%25&label=coverage
)
![versions](https://img.shields.io/badge/python-3.11+-blue)
[![license](https://img.shields.io/badge/license-MIT-green)](./LICENSE)

Check if the datetime in a text file is within the last X hours.
Just a simple utility to read a datetime from a text file and check if the date in it falls within the last X hours from the current time.

## Installation
```bash
pip install git+https://github.com/fcasalen/check_last_x_hours_txt.git
```

## Usage Examples


```python
from check_last_x_hours_txt import datetime_is_in_last_x_hours

# Example 1: Check if the datetime in the file is within the last 24 hours
result = datetime_is_in_last_x_hours("path/to/file.txt")
print(f"Is datetime within the last 24 hours? {result}")

# Example 2: Check if the datetime in the file is within the last 10 hours
result = datetime_is_in_last_x_hours("path/to/file.txt", hours=10)
print(f"Is datetime within the last 10 hours? {result}")
```

## Development
Feel free to contribute! Fork the repository, make your changes, and submit a pull request.

Run the following commands to set up pre-commit hooks for code quality and security checks and to check for any secrets in the codebase before committing.

```bash
pre-commit install
detect-secrets scan > .secrets.baseline
```
