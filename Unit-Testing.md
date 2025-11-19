# Unit Testing

Desktop Agent includes a comprehensive unit test suite to ensure code quality and prevent regressions.

## Quick Start

```bash
# Install test dependencies
pip install -r requirements/test.txt

# Run all tests
pytest

# Run with coverage report
pytest --cov=modules --cov-report=html

# Run specific test file
pytest tests/unit/modules/test_api.py

# Use helper script (multiple modes: all, fast, coverage, verbose, quick)
./helpers/run_tests.sh coverage
```

## Test Organization

Tests follow a structured organization mirroring the codebase:

```
tests/
├── conftest.py              # Global fixtures (mock clients, sample data)
├── unit/
│   └── modules/
│       ├── core/
│       │   ├── test_config.py      # Configuration validation
│       │   └── test_messaging.py   # MQTT message broker
│       ├── collectors/
│       │   └── test_system.py      # System metrics collection
│       ├── test_api.py             # REST API endpoints
│       └── test_commands.py        # Command execution
└── fixtures/                # Shared test data
```

## What's Tested

### Core Components
- **MQTT Messaging** (`test_messaging.py`)
  - State publishing with QoS/retain options
  - Home Assistant MQTT discovery messages
  - Topic construction and validation
  - Attributes publishing and JSON serialization
  - Availability status management

- **REST API** (`test_api.py`)
  - Bearer token authentication
  - Query parameter authentication
  - `/status` endpoint (GET)
  - `/run` endpoint (POST)
  - Security headers
  - Error responses (401, 404, 500)
  - Edge cases (malformed JSON, timing attacks)

- **Command Execution** (`test_commands.py`)
  - Command key validation
  - Shell feature detection (pipes, redirects, variables)
  - Command safety validation
  - Whitelist enforcement
  - Platform-specific execution (Linux/Windows)
  - System power commands

- **System Collectors** (`test_system.py`)
  - CPU metrics (usage, model, frequency, temperature)
  - Memory metrics (usage, total, used, available)
  - Disk metrics (smart detection, usage)
  - Network metrics (bytes sent/received)
  - GPU metrics (usage, temperature, memory)
  - Error handling for unavailable metrics

- **Configuration** (`test_config.py`)
  - MQTT configuration validation
  - Interactive environment detection
  - Version loading
  - Path constants

### Testing Approach

Tests use pytest with:
- **Fixtures**: Reusable test components (mock MQTT clients, sample data)
- **Mocking**: Isolate code from external dependencies (psutil, subprocess, MQTT broker)
- **Parametrization**: Test multiple scenarios efficiently
- **Coverage reporting**: Identify untested code paths

## What's NOT Tested

The following components require integration testing and are out of scope for unit tests:

- **Monitoring Loops** (`modules/monitors/`)
  - Require threading and time mocking
  - Best tested as integration tests

- **Media Monitoring** (`modules/collectors/media.py`)
  - Requires D-Bus and browser automation
  - Platform-dependent

- **Game Monitoring** (`modules/collectors/game.py`)
  - Requires process detection and IGDB API
  - Platform-dependent

- **Update System** (`modules/updater.py`)
  - Requires HTTP mocking and file operations
  - Complex state management

- **Main Application** (`main.py`)
  - End-to-end integration test
  - Requires full environment setup

These components can be added as integration tests in future iterations.

## Running Tests

### Basic Commands

```bash
# Run all tests
pytest

# Run specific test file
pytest tests/unit/modules/test_api.py

# Run tests matching pattern
pytest -k test_authentication

# Run with verbose output
pytest -v

# Stop on first failure
pytest -x

# Run only fast tests (exclude slow tests)
pytest -m "not slow"
```

### Coverage Reports

```bash
# Generate coverage report
pytest --cov=modules

# Generate HTML coverage report
pytest --cov=modules --cov-report=html
# Open htmlcov/index.html in browser

# Generate terminal report with missing lines
pytest --cov=modules --cov-report=term-missing
```

### Helper Script

The `helpers/run_tests.sh` script provides convenient test modes:

```bash
./helpers/run_tests.sh all        # Run all tests (default)
./helpers/run_tests.sh fast       # Fast tests only
./helpers/run_tests.sh coverage   # With coverage report
./helpers/run_tests.sh verbose    # Detailed output
./helpers/run_tests.sh quick      # Stop on first failure
./helpers/run_tests.sh help       # Show usage
```

## Writing Tests

### Test Structure

Follow this pattern for new tests:

```python
import pytest
from unittest.mock import patch, MagicMock

class TestYourFeature:
    """Test suite for your feature."""

    def test_basic_functionality(self):
        """Test basic behavior."""
        # Arrange
        expected = "result"

        # Act
        result = your_function()

        # Assert
        assert result == expected
```

### Using Fixtures

Global fixtures are available from `conftest.py`:

```python
def test_with_mock_mqtt(mock_mqtt_client):
    """Use pre-configured mock MQTT client."""
    broker = MessageBroker(mock_mqtt_client, "test/topic")
    broker.publish_state("sensor", "value")
    mock_mqtt_client.publish.assert_called_once()
```

### Mocking External Dependencies

Mock external libraries to isolate tests:

```python
@patch('modules.collectors.system.psutil.cpu_percent')
def test_cpu_usage(mock_cpu_percent):
    """Test CPU usage collection."""
    mock_cpu_percent.return_value = 45.6
    collector = CPUCollector()
    assert collector.get_usage() == 46.0
```

### Parametrized Tests

Test multiple scenarios efficiently:

```python
@pytest.mark.parametrize("input,expected", [
    ("y", True),
    ("yes", True),
    ("n", False),
    ("no", False),
])
def test_yes_no_prompt(input, expected):
    """Test yes/no prompt parsing."""
    result = parse_yes_no(input)
    assert result == expected
```

## CI/CD Integration

Tests run automatically in the Jenkins pipeline:

1. After repository clone
2. After Python dependencies installed
3. Before application configuration

**Pipeline Behavior**:
- Exit code 0: Tests pass → Build continues
- Exit code 1: Tests fail → Build marked UNSTABLE
- Exit code 2: Test error → Build marked UNSTABLE

Build description is updated with test status: `Tests: PASSED` or `Tests: FAILED`

## Pre-commit Hooks

The project includes a pre-commit hook to check for missing requirements:

```bash
# Install pre-commit hooks
pre-commit install

# Run manually
python .pre-commit-hooks/check-requirements.py

# Automatic on commit
git commit -m "Your changes"
# Hook validates all imports have corresponding requirements
```

## Best Practices

### DO
- ✅ Write tests for new features
- ✅ Mock external dependencies (MQTT, psutil, subprocess)
- ✅ Test both success and error cases
- ✅ Run tests before committing
- ✅ Keep tests fast (< 2 minutes total)
- ✅ Use descriptive test names
- ✅ Follow existing test patterns

### DON'T
- ❌ Skip tests when adding features
- ❌ Test implementation details
- ❌ Use real MQTT brokers or external services
- ❌ Make tests dependent on each other
- ❌ Commit code with failing tests
- ❌ Test third-party library behavior

## Troubleshooting

### Tests Fail with "No module named 'pytest'"
```bash
pip install -r requirements/test.txt
```

### Tests Fail with "MQTT broker connection refused"
Tests should use mocked MQTT clients. Check that tests import from `conftest.py`:
```python
def test_example(mock_mqtt_client):  # ✅ Uses fixture
    pass
```

### Coverage Report Shows Low Coverage
Focus on testing:
1. Core business logic
2. Edge cases and error handling
3. Security-critical code (authentication, validation)

Don't worry about:
- Third-party library code
- Trivial getters/setters
- Platform-specific code you can't run

### Test Execution is Slow
Use markers to skip slow tests during development:
```bash
pytest -m "not slow"
```

## Additional Resources

- **Pytest Documentation**: https://docs.pytest.org/
- **Test Files**: Browse `tests/` directory for examples
- **Global Fixtures**: See `tests/conftest.py`
- **Configuration**: See `pytest.ini`
