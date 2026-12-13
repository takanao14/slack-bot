# Slack Bot (Socket Mode)

A Slack Socket Mode bot built with [slack-go](https://github.com/slack-go/slack).

## Features

- Socket Mode event handling (mentions and messages)
- Text and emoji rendering to PPM for LED displays
- Separate emoji list/image caches refreshed by `emoji_changed` events
- gRPC image delivery with retries and timeouts
- Environment-based configuration
- Structured logging with `log/slog`
- Graceful shutdown

## Project Structure

```
slack-bot/
├── cmd/slack-bot/     # Entrypoint (main.go)
├── internal/
│   ├── bot/           # Socket Mode event loop
│   ├── config/        # Environment configuration
│   ├── handlers/      # Slack event handlers
│   ├── httpserver/    # Liveness probe and metrics endpoints
│   ├── image/         # Text and emoji rendering
│   └── metrics/       # Prometheus collectors
├── pkg/
│   └── led/client/    # LED service client
├── go.mod
└── README.md
```

## Setup

### 1. Environment Variables

Set the required variables and any optional overrides:

```bash
export SLACK_BOT_TOKEN="xoxb-your-bot-token"
export SLACK_APP_TOKEN="xapp-your-app-token"
export SLACK_BOT_FONT_PATH="/path/to/font.ttf"
export SLACK_BOT_HEALTH_ADDR=":8080"                            # Optional; default: :8080, empty disables
export SLACK_BOT_LED_ADDR="localhost:50051"                     # Optional; default: localhost:50051
export SLACK_BOT_LED_IMAGE_DURATION_SECONDS="10"                # Optional; main display seconds, default: 10
export SLACK_BOT_LED_SCROLL_CYCLES="0"                           # Optional; horizontal cycles, default: 0
export SLACK_BOT_LED_MIN_DISPLAY_SECONDS="0"                     # Optional; minimum main display seconds, default: 0
export SLACK_BOT_LED_CONNECT_TIMEOUT_SECONDS="10"               # Optional; seconds, default: 10
export SLACK_BOT_LED_OPERATION_TIMEOUT_SECONDS="30"             # Optional; seconds, default: 30
export SLACK_BOT_EMOJI_LIST_CACHE_TTL_SECONDS="86400"           # Optional; seconds, default: 24h
export SLACK_BOT_EMOJI_IMAGE_CACHE_TTL_SECONDS="86400"          # Optional; seconds, default: 24h
export DEBUG="true"                                             # Optional; enables debug logs
```

### 2. Slack App Configuration

1. Create an app at [Slack API](https://api.slack.com/apps).
2. Enable **Socket Mode**.
3. Under **Event Subscriptions**, subscribe to:
   - `message.channels`
   - `emoji_changed`
   - `app_mention` (optional; a mention also arrives as a channel message, and only that copy is rendered).
4. Under **OAuth & Permissions**, add:
   - `chat:write`
   - `channels:history`
   - `emoji:read` (for custom emojis)
   - `app_mentions:read` (only if `app_mention` is subscribed)
5. Copy the Bot User OAuth Token and App-Level Token.

## Build and Run

### Running Locally

Use tokens from a separate development Slack app. Slack delivers each event to only
one Socket Mode connection, so a local run with the production tokens takes events
away from the deployed bot.

```bash
# Install dependencies
go mod download

# Run
make run
```

### Building

```bash
# Build bin/slack-bot
make build

# Run directly
./bin/slack-bot
```

### Container Image

```bash
docker build -t slack-bot .
docker run --rm -p 8080:8080 -e SLACK_BOT_TOKEN=xoxb-... -e SLACK_APP_TOKEN=xapp-... slack-bot
```

The image bundles BIZ UDPGothic (proportional cut) in `/usr/share/fonts/BIZUDGothic/` and sets `SLACK_BOT_FONT_PATH` accordingly, requiring only two Slack tokens.

### Other Make Targets

```bash
make help    # Show available targets
make test    # Run tests
make image   # Build the container image
make clean   # Remove build artifacts
make fmt     # Format the code
make lint    # Run the linter
```

## Deployment

Images are published to `ghcr.io/takanao14/slack-bot` by CI on `v*` tags; pull requests build without pushing. The tag becomes the version reported on the first log line.

Only `SLACK_BOT_TOKEN` and `SLACK_APP_TOKEN` are secrets. Leave `SLACK_BOT_FONT_PATH` unset to use the bundled font.

- **`terminationGracePeriodSeconds` must exceed `SLACK_BOT_LED_OPERATION_TIMEOUT_SECONDS`** (e.g., 60 covers the default of 30). Shutdown drains the event loop before closing the font face and gRPC connection to avoid data races; an in-flight send can hold the drain for the entire operation timeout.
- **Replicas are safe to scale.** Slack delivers each event to exactly one of up to 10 Socket Mode connections, so rolling updates never render messages twice. Note that each Pod maintains its own emoji cache.
- **The LED connection is plaintext gRPC**, dialed outbound to `SLACK_BOT_LED_ADDR` and established lazily. An unreachable LED service logs a warning rather than preventing the bot from starting.
- **Probe `GET /healthz`** on the `SLACK_BOT_HEALTH_ADDR` port (8080 by default). `GET /metrics` is also served on the same port.

## Usage

### Displaying Messages on LED

Channel messages are rendered as PPM images and sent to the LED service over gRPC.
Both custom Slack emojis and Unicode emojis are supported.
`SLACK_BOT_LED_IMAGE_DURATION_SECONDS` controls the main image display time. It
does not include server-side eye-catch playback, decoding, or display preparation;
the LED service's overall worker timeout may still cap the display time.
Set `SLACK_BOT_LED_SCROLL_CYCLES` to a positive value to request cycle-based
scrolling, and optionally set `SLACK_BOT_LED_MIN_DISPLAY_SECONDS`. The duration
remains in the request as a fallback for older LED servers. New servers ignore
that duration when cycles are enabled and stop only after both cycle and minimum
time conditions are satisfied, unless the worker timeout or shutdown interrupts
playback.

## HTTP Endpoints

Both endpoints share the `SLACK_BOT_HEALTH_ADDR` listener, which starts before the Slack connection to prevent probe failures during `auth.test` retries. Set this variable to an empty string to run without a listener.

`GET /healthz` returns 200 while the process is running. It deliberately ignores the Slack connection status to prevent restart loops during a Slack outage.

`GET /metrics` serves Prometheus. Beside the Go runtime collectors:

| Metric | Type | Meaning |
|---|---|---|
| `slack_bot_socket_connected` | gauge | Whether the Socket Mode connection is established |
| `slack_bot_led_send_total{result}` | counter | LED image sends by outcome |
| `slack_bot_led_send_duration_seconds` | histogram | Time spent in a LED image send |
| `slack_bot_messages_rendered_total` | counter | Messages rendered to an image |
| `slack_bot_render_failures_total` | counter | Messages that could not be rendered |

`slack_bot_socket_connected` is the primary signal for connection status, as the process remains healthy regardless of Slack's availability.

## Logging

The bot emits JSON logs with `log/slog`:

- **INFO**: Operations
- **DEBUG**: Debug details when `DEBUG=true`
- **ERROR**: Errors

## Development

### Pull Requests and Releases

All updates to `main`, including dependency updates from bots, must go through a
pull request. The `protect-main` ruleset requires the GitHub Actions checks named
`test` and `image`, with no required approvals and no bypass actors. Deletion and
force pushes remain prohibited. Branches must be up to date with `main` before
merging so the required checks validate the current base.

CI runs on every pull request without path filters. `test` checks formatting,
runs `go vet`, and runs tests with the race detector. After `test` succeeds,
`image` builds the container and checks `/healthz`; pull requests do not publish
images. A failed `test` blocks merging even when its dependent `image` job is
skipped. Keep these check names stable when editing CI.

Releases continue to use `v*` tags. Tag-triggered CI runs the tests, builds and
smoke-tests the image, and only then publishes it. Merging a pull request does
not publish an image or deploy it.

Before merging any `github.com/takanao14/led-image-api` update, confirm the API
version actually deployed on the LED device and check compatibility with that
version. Passing CI alone does not establish device compatibility; retain this
manual check for dependency updates labeled `led-api`.

### Adding a New Handler

To add an event handler:

1. Create a new file in `internal/handlers/`.
2. Implement the handler struct and methods.
3. Initialize and register the handler in `internal/bot/bot.go`.

### Customization

- Message processing and display: `internal/handlers/message.go`
- Image rendering (font and size): `internal/image/text2image.go`
- gRPC client settings: `pkg/led/client/image_client.go`

## Troubleshooting

### Connection Issues

- Verify `SLACK_BOT_TOKEN` and `SLACK_APP_TOKEN`.
- Confirm Socket Mode is enabled.
- Check network connectivity.

### Not Receiving Events

- Confirm the required **Event Subscriptions** and OAuth scopes.

## License

MIT
