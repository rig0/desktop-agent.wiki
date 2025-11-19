# Architecture

## Overview

Desktop Agent follows a modular, layered architecture that separates concerns and promotes maintainability. The application is designed around a clear separation between data collection, publishing, core infrastructure, and optional features.

## Design Principles

1. **Separation of Concerns**: Each module has a single, well-defined responsibility
2. **Modularity**: Features can be enabled/disabled independently
3. **Testability**: Components can be tested in isolation
4. **Reusability**: Core components can be used across multiple features
5. **Security First**: Security is built into the design, not added later
6. **Thread Safety**: All monitoring modules run safely in separate threads

## Design Rationale

Key architectural decisions and their reasoning:

**Collectors vs Monitors Separation**
- Collectors are pure data-gathering functions without I/O dependencies
- Enables isolated testing without MQTT or network requirements
- Monitors handle publishing logic and infrastructure concerns

**Thread-Based Concurrency**
- Blocking sensor APIs and MQTT client require thread-based approach
- Independent monitoring intervals for different data sources
- Simpler coordination than async for this use case

**MQTT Over HTTP-Only**
- Real-time push updates vs polling overhead
- Native Home Assistant integration via MQTT discovery
- Lower bandwidth and latency for continuous monitoring
- REST API provided as optional supplement

## Architectural Layers

```
┌─────────────────────────────────────────────────────────────┐
│                     Main Application                        │
│                        (main.py)                            │
│   - Entry point and orchestration                           │
│   - Thread coordination and lifecycle management            │
│   - Signal handling and graceful shutdown                   │
└─────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────┐
│                    Feature Layer                            │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐       │
│  │   Commands   │  │   REST API   │  │   Updater    │       │
│  │  (optional)  │  │  (optional)  │  │  (optional)  │       │
│  └──────────────┘  └──────────────┘  └──────────────┘       │
└─────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────┐
│                    Monitoring Layer                         │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐       │
│  │    System    │  │     Game     │  │    Media     │       │
│  │   Monitor    │  │   Monitor    │  │   Monitor    │       │
│  └──────────────┘  └──────────────┘  └──────────────┘       │
│         │                  │                  │             │
│         └──────────────────┴──────────────────┘             │
└─────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────┐
│                 Data Collection Layer                       │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐       │
│  │    System    │  │     Game     │  │    Media     │       │
│  │  Collector   │  │  Collector   │  │  Collector   │       │
│  └──────────────┘  └──────────────┘  └──────────────┘       │
└─────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────┐
│                      Core Layer                             │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐       │
│  │    Config    │  │   Messaging  │  │  Discovery   │       │
│  │              │  │    (MQTT)    │  │     (HA)     │       │
│  └──────────────┘  └──────────────┘  └──────────────┘       │
└─────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────┐
│                     Utility Layer                           │
│  Platform | Formatting | Color | Playtime | IGDB | ...      │
└─────────────────────────────────────────────────────────────┘
```

## Layer Details

### 1. Core Layer (`modules/core/`)

Foundation infrastructure used throughout the application.

**config.py** - Configuration Management
- Loads and validates configuration from `config.ini`
- Provides configuration constants to all modules
- Handles first-run setup with template creation
- Manages paths and environment setup

**messaging.py** - MQTT Abstraction
- Provides `MessageBroker` class for MQTT operations
- Abstracts paho-mqtt implementation details
- Thread-safe message publishing
- Simplifies MQTT client usage across modules

**discovery.py** - Home Assistant Discovery
- Manages HA MQTT discovery protocol
- Publishes device and sensor configurations
- Handles binary sensors, sensors, and update entities
- Maintains device information and relationships

### 2. Data Collection Layer (`modules/collectors/`)

Responsible for gathering data without any publishing logic.

**system.py** - System Information
- Collects CPU, memory, disk, network metrics
- Reads temperature sensors
- Queries GPU information
- Platform-agnostic data gathering

**game.py** - Game Information
- Detects running games from process list
- Fetches metadata from IGDB API
- Tracks playtime via Lutris integration
- Caches game data and artwork

**media.py** - Media Playback
- Monitors media players via MPRIS (Linux media player standard) or Windows APIs
- Extracts playback metadata (title, artist, album)
- Retrieves media thumbnails/artwork
- Detects playback state changes

### 3. Monitoring Layer (`modules/monitors/`)

Publishes collected data to MQTT at regular intervals.

**system.py** - System Monitoring
- Periodically collects system information
- Publishes to MQTT topics
- Manages HA discovery for system sensors
- Runs in dedicated thread

**game.py** - Game Monitoring
- Monitors for game state changes
- Publishes game information when detected
- Handles game artwork and covers
- Provides playtime from Lutris

**media.py** - Media Monitoring
- Tracks media playback state
- Publishes media metadata
- Handles media thumbnails
- Detects player changes

### 4. Feature Layer (`modules/`)

Optional features that can be enabled independently.

**commands.py** - Command Execution
- Secure command whitelisting
- Multiple security validation layers
- Shell feature control
- Cross-platform command execution
- Audit logging

**api.py** - REST API
- Flask-based HTTP server
- Bearer token authentication
- System status endpoint
- Command execution endpoint
- Security headers

**updater.py** - Update Manager
- GitHub release monitoring
- Multi-channel support (stable/beta/nightly)
- Automatic or manual updates
- Version tracking and verification
- Safe update application

### 5. Utility Layer (`modules/utils/`)

Shared utilities used across multiple modules.

**platform.py** - Platform Detection
- OS detection and identification
- Platform-specific logic routing

**formatting.py** - Data Formatting
- Byte size formatting
- Data type conversions
- Consistent output formatting

**color.py** - Color Extraction
- Dominant color extraction from images
- Used for media artwork theming

**playtime.py** - Playtime Tracking
- Lutris database integration
- Game playtime queries

**igdb.py** - IGDB Integration
- IGDB (Internet Game Database) API client
- Game metadata fetching
- Artwork downloading

**deployment.py** - CI/CD Integration
- Pipeline notification helpers
- Development tooling

## Data Flow

### System Monitoring Flow
```
1. System Monitor (thread) starts
2. Every N seconds (PUBLISH_INT):
   a. Calls SystemInfoCollector.collect()
   b. Receives system metrics dictionary
   c. Publishes combined JSON to status topic
   d. Updates HA discovery for dynamic sensors if needed
3. Repeat until stop signal received

All system sensors extract their values from the combined JSON
using Home Assistant value templates ({{ value_json.cpu_usage }})
```

### Game Monitoring Flow
```
1. Game Monitor (thread) starts
2. Continuously polls for game changes:
   a. Calls GameCollector.get_current_game()
   b. If game detected:
      - Fetch IGDB metadata
      - Download artwork
      - Publish game state and attributes
      - Publish cover and artwork images
   c. If no game:
      - Publish idle state
3. Repeat until stop signal received
```

### Command Execution Flow
```
1. MQTT message received on {device_id}/run topic
2. MQTT callback extracts command key
3. run_predefined_command() called:
   a. Validate command key format
   b. Check if command exists in commands.ini
   c. Load command configuration
   d. Validate platform compatibility
   e. Execute command (with or without shell)
   f. Return result
4. Publish result to {device_id}/run_result
5. Log execution with full context
```

### Update Flow
```
1. Update Manager thread starts
2. Every N seconds (UPDATES_INT):
   a. Fetch latest version from GitHub
   b. Compare with installed version
   c. If newer version available:
      - Publish update state to MQTT
      - If auto_install enabled:
        * Download release archive
        * Extract to temp directory
        * Apply update (copy files)
        * Update VERSION file
      - If manual mode:
        * Wait for install trigger via MQTT
3. Repeat until stop signal received
```

## Thread Architecture

### Thread Management

Desktop Agent uses multiple daemon threads for concurrent operations:

```
Main Thread
├── MQTT Client Loop (paho-mqtt background thread)
├── System Monitor Thread
├── Game Monitor Thread (if enabled)
├── Media Monitor Thread (if enabled)
├── API Server Thread (if enabled)
└── Update Manager Thread (if enabled)
```

### Thread Coordination

**Stop Events**: Threads use `threading.Event` for clean shutdown coordination
```python
stop_event = threading.Event()
# Thread checks: if stop_event.is_set(): break
```

**Connection State**: Shared `ConnectionState` object tracks MQTT connectivity
```python
conn_state = ConnectionState()
conn_state.wait_for_connection(timeout=30)  # Block until connected
```

**Global Exit Flag**: Application-wide shutdown signal
```python
exit_flag = threading.Event()  # Set on SIGINT/SIGTERM
```

### Thread Safety

1. **MQTT Client**: paho-mqtt handles thread-safe publishing internally
2. **Shared State**: Minimal shared state, mostly read-only config
3. **Stop Coordination**: Event-based signaling prevents race conditions
4. **Independent Operations**: Threads operate on separate data sources

## Connection Management

### MQTT Connection

**Initial Connection**:
```python
1. Configure client (auth, LWT, callbacks)
2. Call connect_with_retry() with exponential backoff
3. Start MQTT client loop (background thread)
4. Wait for on_connect callback confirmation
5. Proceed with module initialization
```

**Reconnection**:
```python
1. Automatic reconnection handled by paho-mqtt
2. on_disconnect callback logs disconnect reason
3. Client automatically attempts reconnection
4. on_connect callback re-subscribes to topics
5. Monitors resume publishing when reconnected
```

**Last Will and Testament (LWT)** - MQTT feature for connection status:
```python
topic: desktop/{device_id}/availability
payload: "offline"
retained: true
# Published automatically by broker on disconnect
```

## Configuration System

### Configuration Loading
```
1. Application starts
2. Check for data/config.ini
3. If missing:
   - Start config wizard
   - Continue loading app
4. If exists:
   - Parse INI file
   - Validate required sections
   - Set defaults for optional values
   - Fail fast on critical errors
5. Export as module-level constants
```

### Configuration Hierarchy
```
1. Required (app won't run without):
   - [device]: name, interval
   - [mqtt]: broker, port, username, password

2. Optional with defaults:
   - [mqtt]: connection timeouts, retry settings
   - [updates]: interval, channel, auto_install

3. Conditional (required if module enabled):
   - [igdb]: client_id, token (if game_monitor enabled)
   - [api]: auth_token (recommended if api enabled)

4. Feature flags:
   - [modules]: api, commands, media_monitor, game_monitor, updates
```

## MQTT Topics Structure

### Data Topic Hierarchy
```
desktop/{device_id}/
├── availability                    # Online/offline (LWT)
├── status                          # Combined JSON with all system metrics
├── game/
│   ├── state                      # Game state (playing/idle)
│   ├── attrs                      # Game metadata (JSON)
│   ├── cover                      # Game cover image (binary)
│   └── artwork                    # Game artwork (binary)
├── media/
│   ├── state                      # Media state (playing/paused/idle)
│   ├── attrs                      # Media metadata (JSON)
│   └── thumbnail                  # Media thumbnail (binary)
├── run                            # Command input (JSON)
├── run_result                     # Command output (JSON)
└── update/
    ├── state                      # Update status (JSON)
    └── install                    # Install trigger (empty payload)
```

### Home Assistant Discovery Topics
```
homeassistant/
├── sensor/{device_id}/
│   ├── hostname/config            # System sensors
│   ├── cpu_usage/config
│   ├── memory_usage/config
│   ├── disk_usage/config
│   ├── gpu0_temperature_c/config  # (dynamic)
│   ├── media_status/config        # Media sensor
│   └── game_status/config         # Game sensor
└── camera/{device_id}/
    ├── media_thumbnail/config     # Media camera
    ├── game_cover/config          # Game cameras
    └── game_artwork/config
```

### System Monitor Publishing

The System Monitor publishes system metrics as a single combined JSON payload:

**Data Topic**: `desktop/{device_id}/status` - All system metrics in one JSON message

All system sensors use Home Assistant MQTT discovery with value templates to extract their specific values from the combined JSON payload. For example:
- CPU Usage sensor uses: `{{ value_json.cpu_usage }}`
- Memory Usage sensor uses: `{{ value_json.memory_usage }}`
- GPU Temperature sensor uses: `{{ value_json.gpu0_temperature_c }}`

This ensures atomic updates where all sensor values come from the same snapshot, eliminating race conditions and reducing MQTT message volume by ~93%.

### Topic Payload Types

**State Topics**:
- `availability`: "online" | "offline"
- `status`: JSON object with all system metrics
- `game/state`: "playing" | "idle"
- `media/state`: "playing" | "paused" | "idle"

**Attribute Topics** (JSON):
- `game/attrs`: Game metadata dictionary
- `media/attrs`: Media metadata dictionary

**Binary Topics** (images):
- `game/cover`: JPEG/PNG image data
- `game/artwork`: JPEG/PNG image data
- `media/thumbnail`: JPEG/PNG image data

**Command Topics** (JSON):
- `run`: `{"command": "command_name"}`
- `run_result`: `{"success": bool, "output": str}`
- `update/state`: Update status dictionary
- `update/install`: Empty payload (trigger only)

## Security Architecture

### Defense in Depth

**Layer 1: Command Whitelisting**
- Only explicitly defined commands can execute
- Commands must be in commands.ini
- Module must be enabled

**Layer 2: Input Validation**
- Command keys validated with regex
- Maximum length limits enforced
- Special character restrictions

**Layer 3: Shell Control**
- Shell disabled by default
- Explicit opt-in required per command
- Shell metacharacter detection

**Layer 4: API Authentication**
- Bearer token required (recommended)
- Constant-time comparison prevents timing attacks
- Failed attempts logged with IP

**Layer 5: Audit Logging**
- All command executions logged
- API access logged
- Authentication failures logged
- Full context captured

### Security Best Practices

1. **Configuration Security**: Protect config files from unauthorized access
2. **Token Security**: Use strong, random tokens for API
3. **Network Security**: Use firewall rules to restrict access
4. **Update Security**: Signature tracking prevents replay attacks
5. **Logging Security**: Monitor logs for suspicious activity

## Error Handling

### Strategy

**Fail Fast**: Critical errors stop application
- Missing configuration
- MQTT connection failure (after retries)
- Invalid IGDB credentials (if game_monitor enabled)

**Graceful Degradation**: Non-critical errors logged but don't stop app
- Individual sensor read failures
- Network timeouts during update checks
- IGDB API rate limiting
- Missing media thumbnails

**Retry Logic**: Automatic recovery where appropriate
- MQTT reconnection with exponential backoff
- GitHub API requests with timeout
- IGDB API requests with rate limit handling

### Error Logging

All errors logged with appropriate levels:
- `ERROR`: Serious issues requiring attention
- `WARNING`: Issues that may need investigation
- `INFO`: Normal operational messages
- `DEBUG`: Detailed troubleshooting information

## Performance Considerations

### Efficiency

1. **Polling Intervals**: Configurable to balance freshness vs load
2. **Atomic Updates**: System sensors publish as single JSON message (~93% reduction in MQTT messages)
3. **Data Caching**: Game metadata and artwork cached
4. **Conditional Publishing**: Only publish when data changes (game/media)
5. **Lazy Loading**: Modules only loaded when enabled
6. **Thread Isolation**: Independent threads prevent blocking

### Resource Usage

**Typical Resource Consumption**:
- Memory: 50-100 MB (varies with enabled modules)
- CPU: < 1% average (spikes during collection)
- Network: Minimal (MQTT messages, occasional API calls)
- Disk: < 50 MB (app + cache)

**Optimization Techniques**:
- Efficient sensor queries (platform-specific APIs)
- Reuse of MQTT connection
- Cached game/media metadata
- Compressed image publishing

## Extensibility

### Adding New Collectors

1. Create collector in `modules/collectors/`
2. Implement data collection methods
3. Return standardized data structures
4. No MQTT dependencies

### Adding New Monitors

1. Create monitor in `modules/monitors/`
2. Use existing collector
3. Use MessageBroker for publishing
4. Implement thread-safe start/stop

### Adding New Features

1. Create module in `modules/`
2. Add configuration to config.ini
3. Add feature flag to `[modules]`
4. Initialize in main.py if enabled

### Adding New Utilities

1. Create utility in `modules/utils/`
2. Implement reusable functionality
3. Import where needed
4. Keep platform-independent if possible

## Testing Strategy

### Unit Testing (Recommended)

**Collectors**: Test data collection in isolation
```python
def test_system_collector():
    collector = SystemInfoCollector()
    data = collector.collect()
    assert 'cpu_usage' in data
    assert 0 <= data['cpu_usage'] <= 100
```

**Utilities**: Test helper functions
```python
def test_format_bytes():
    assert format_bytes(1024) == "1.00 KB"
    assert format_bytes(1048576) == "1.00 MB"
```

### Integration Testing

**Monitor Testing**: Test with mock MessageBroker
```python
def test_system_monitor():
    broker = MockMessageBroker()
    monitor = SystemMonitor(collector, broker, ...)
    monitor.publish_once()
    assert broker.published_topics['system/state'] == 'online'
```

### Manual Testing

1. Enable modules one at a time
2. Verify MQTT messages in broker
3. Check Home Assistant discovery
4. Test command execution
5. Monitor logs for errors

## Future Enhancements

### Potential Improvements

1. **Database Integration**: Store historical metrics
2. **Configuration UI**: Web-based configuration
3. **Plugin System**: Dynamic module loading
4. **Rate Limiting**: Protect API from abuse
5. **Health Checks**: Self-monitoring endpoints

## Summary

Desktop Agent's architecture prioritizes:
- **Modularity**: Independent, reusable components
- **Security**: Multiple defense layers
- **Reliability**: Automatic recovery and graceful degradation
- **Performance**: Efficient resource usage
- **Maintainability**: Clear structure and documentation
- **Extensibility**: Easy to add new features
