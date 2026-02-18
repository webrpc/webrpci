# webrpci - Interactive WebRPC TUI Client

## Original Prompt

Build a Go TUI called "webrpci" that:
- Reads a webrpc `.gen.json` schema file (passed via CLI flag)
- Uses Go + bubbletea + lipgloss
- Shows services and method names, lets user select one
- Shows argument names for the selected method, allows typing values in
- Executes the RPC call
- Has history stored in `~/.webrpci_history` for recent commands/arguments
- Supports setting custom request headers (`Content-Type: application/json` is implicit)
- Layout: three vertical panes (methods | request/history | response)
- Response output is pretty-printed JSON with syntax highlighting
- Lives in `cmd/webrpci` (to be moved to a separate package later)

## Architecture Decisions

### Single-file design
Everything is in `main.go` (~640 lines). This was intentional since it will be
moved to its own repo/package later. Keeping it in one file makes the extraction
trivial - just copy the file and update the module path.

### Dependencies
All dependencies were already in the project's `go.mod`:
- `github.com/charmbracelet/bubbletea` - TUI framework (Elm-architecture)
- `github.com/charmbracelet/bubbles` - textarea and viewport components
- `github.com/charmbracelet/lipgloss` - styling and layout
- `github.com/spf13/pflag` - CLI flag parsing

No new dependencies were added.

### WebRPC Schema Parsing

The `.gen.json` schema has this structure:
```json
{
  "webrpc": "v1",
  "name": "trails-api",
  "version": "v1-...",
  "types": [...],
  "services": [...],
  "errors": [...]
}
```

**Two method input patterns exist:**

1. **Inline fields** (`succinct: false` or absent) - Method inputs/outputs are
   flat field arrays directly on the method. Example: `Ping`, `GetExchangeRate`,
   `GetCountryList`. The JSON request body maps each input name to its value.

2. **Wrapped request struct** (`succinct: true`) - Single input field whose type
   is a named request struct (e.g., `GetTokenPricesRequest`). The JSON body
   should contain the **flattened fields of that struct**, not wrapped in a key.

This distinction is critical for correct template generation and request building.

**Type system supported:**
- Primitives: `string`, `bool`, `int`, `int32`, `int64`, `uint8`, `uint32`,
  `uint64`, `float32`, `float64`, `bigint`, `timestamp`, `any`
- Arrays: `[]TypeName`
- Maps: `map<K,V>`
- Named types: references to enum or struct definitions
- Enums: default to first enum value name
- Structs: recursively expanded (depth-limited to 3)

**Hidden fields:** Fields with `{"json": "-"}` in their meta are internal-only
and excluded from templates and input forms.

### Layout Design

```
┌────────────────────┬─────────────────────────┬─────────────────────────────┐
│ METHODS            │ REQUEST                 │ RESPONSE                    │
│                    │                         │                             │
│ TrailsAdmin        │ Headers:                │ {                           │
│   AdminRequeue...  │   Authorization: ...    │   "version": "dev"          │
│   AdminRebuild...  │                         │ }                           │
│ TrailsOnramp       │ (3 in history, ^p)      │                             │
│   GetMeldService.. │ Body:                   │                             │
│ Trails             │ {                       │                             │
│ > Ping         (0) │   "tokens": [...]       │                             │
│   RuntimeStatus(0) │ }                       │                             │
│   Clock        (0) │                         │                             │
│   GetTokenPri..(1) │                         │                             │
├────────────────────┴─────────────────────────┴─────────────────────────────┤
│ tab:pane | ^x:run | F2:header | /:filter | ^p/^n:history | q:quit  200 2ms│
└────────────────────────────────────────────────────────────────────────────┘
```

**Pane widths:** 22% / 38% / 40% of terminal width, with min/max clamping to
stay usable at different terminal sizes.

**Left pane (methods):**
- Methods grouped under service name headers (yellow/bold)
- Selected method highlighted with inverted colors (cyan bg, dark fg)
- Deprecated methods shown dimmed
- Input count shown as suffix e.g. `(3)` to hint complexity
- Scrolls to keep cursor visible

**Middle pane (request):**
- Custom headers displayed at top (sorted alphabetically)
- History indicator: shows count or active history position with timestamp
- Editable textarea for JSON request body
- Auto-populated with a template when switching methods

**Right pane (response):**
- Shows help/keybindings before first request
- After execution: syntax-highlighted JSON in a scrollable viewport
- Loading state shown during request

**Header bar:** Shows `webrpci`, schema name/version, full RPC URL, and method
documentation comment.

**Footer bar:** Context-sensitive - shows keybindings normally, shows input
prompts during filter/header-edit modes, shows HTTP status + duration after
requests.

### Key Bindings

| Key | Context | Action |
|-----|---------|--------|
| `tab` | Any pane | Cycle to next pane (method -> request -> response -> method) |
| `esc` | Request/Response | Go back to method pane |
| `shift+tab` | Response | Go back to request pane |
| `j` / `down` | Method pane | Move cursor down |
| `k` / `up` | Method pane | Move cursor up |
| `g` / `home` | Method pane | Jump to first method |
| `G` / `end` | Method pane | Jump to last method |
| `enter` | Method pane | Jump to request editor |
| `/` | Method pane | Enter filter mode |
| `ctrl+x` | Any pane | Execute the current request |
| `ctrl+r` | Request pane | Reset body to default template |
| `ctrl+p` | Request pane | Load previous history entry for this method |
| `ctrl+n` | Request pane | Load next history entry (or back to template) |
| `F2` | Any pane | Add/edit a custom header (two-step: name then value) |
| `q` | Method/Response | Quit |
| `ctrl+c` | Any | Force quit |

**Why F2 for headers instead of ctrl+h:** In many terminals `ctrl+h` sends
backspace. F2 is unambiguous and commonly used for "edit" in TUI apps.

**Why ctrl+x for execute:** Avoids conflicts with textarea editing keys.
Available in all panes so you can fire a request without switching context.

### Request Execution

- HTTP POST to `{baseURL}/rpc/{ServiceName}/{MethodName}`
- `Content-Type: application/json` always set (never shown in UI)
- Custom headers applied on top
- 30-second timeout
- Response pretty-printed before display
- On completion: automatically switches to response pane

### History System

**Storage:** `~/.webrpci_history` as a JSON array of entries.

**Entry structure:**
```json
{
  "timestamp": "2026-02-18T...",
  "service": "Trails",
  "method": "GetTokenPrices",
  "url": "http://localhost:4424/rpc/Trails/GetTokenPrices",
  "headers": {"Authorization": "Bearer ..."},
  "request_body": "{\"tokens\": [...]}",
  "response": "{\"tokenPrices\": [...]}",
  "status_code": 200,
  "duration": 220000000
}
```

**Behavior:**
- Saved after every successful response
- Capped at 200 entries (oldest pruned)
- Browsable per-method with `ctrl+p` / `ctrl+n` (most recent first)
- History entry shows timestamp and HTTP status when browsing
- `ctrl+n` past the newest entry resets to the default template

### JSON Syntax Highlighting

Custom token-based highlighter using Nord color palette:
- **Keys:** `#88C0D0` (frost cyan)
- **Strings:** `#A3BE8C` (aurora green)
- **Numbers:** `#B48EAD` (aurora purple)
- **Booleans:** `#D08770` (aurora orange)
- **Null:** `#808080` (gray)
- **Braces/brackets:** `#ECEFF4` (snow white)

The highlighter works by scanning the pretty-printed JSON character by character,
detecting string boundaries (with escape handling), and applying lipgloss styles
to each token. It distinguishes keys from string values by looking ahead for a
colon after the closing quote.

### Template Generation

When a method is selected, a JSON template is auto-generated:
- Empty methods: `{}`
- Succinct methods: fields of the request struct are flattened into the top-level object
- Inline methods: each input becomes a top-level key
- Nested structs expanded recursively (max depth 3 to avoid infinite recursion)
- Arrays get one example element
- Enums default to their first value
- Numbers default to `0`, strings to `""`, bools to `false`

## Testing Notes

Verified against a local trails-api server at `localhost:4424`:
- `Ping` -> `{"version": "dev"}` (no inputs, 200 OK, ~2ms)
- `RuntimeStatus` -> full status object with health, runnables, services (~300ms)
- `GetTokenPrices` with USDC on mainnet -> price data (~220ms)
- Schema parsing: all 3 services, 38 methods, 136 types loaded correctly
- Template generation verified for: `Ping`, `GetExchangeRate`, `GetTokenPrices`,
  `GetChains`, `GetTokenList`, `SearchIntents`

## Future Improvements / Ideas

- [ ] Tab-completion for enum values in the request editor
- [ ] Type validation of JSON body before sending (highlight errors)
- [ ] Response body search (ctrl+f in response pane)
- [ ] Copy response to clipboard
- [ ] Save/load named request presets per method
- [ ] Show request/response types inline (field names, types, optional markers)
- [ ] Multiple base URLs / environment switching
- [ ] WebSocket streaming support for long-polling methods
- [ ] Color theme configuration
- [ ] Export history to curl commands
- [ ] Mouse support for pane selection and method clicking
- [ ] Show response headers (expandable section)
- [ ] Side-by-side diff of two responses from history
- [ ] Auto-detect schema file from common locations (./proto/*.gen.json)
