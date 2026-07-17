Research Report: "Connecting C++ Messages to Python Logging"

Talk focus: the `ColumnarToolWrapperPython` C++ Message Logging Integration (README section "C++ Message Logging Integration"), how it plugs into ATLAS's `asg::MessagePrinterOverlay` mechanism, and why the pattern generalizes far beyond columnar tools to any Python-driven use of AnalysisBase/xAODAnalysis C++ code.

Everything below was verified by reading the actual source in this checkout (`columnar-athena/`, ColumnarAnalysis 25.2.49 nightly `2026-06-30T2100`) and by running live code against a built copy (`build/x86_64-el9-gcc14-opt/setup.sh` sourced, `venv/bin/python`). Blocks marked "Verified live output" are copy-pasted from actual runs in this session, not reconstructed from memory or the README.

Diagrams are given as Mermaid source — paste directly into any Mermaid-capable renderer (Marp, reveal.js with mermaid plugin, mermaid.live, GitHub/GitLab markdown, etc.).

---

## 0. Verbatim README section (ground truth for wording/examples)

This is the exact text of the README section this talk is about (`PhysicsAnalysis/Columnar/ColumnarToolWrapperPython/README.md`, "C++ Message Logging Integration" through "Auto-Cleanup"). Keep this around as the canonical source of example code and phrasing — everything else in this report explains *why* it works and extends it with further demos, but should not contradict this text.

> ## C++ Message Logging Integration
>
> C++ tool messages route to Python's `logging` module automatically on import via the `"atlas"` logger. The default level is INFO and the default format closely matches the C++ `MessagePrinter` output:
>
> ```
> ToolSvc.myTool           INFO    Efficiency type is = RECO
> ToolSvc.myTool           INFO    JPsi based low pt SF will start to rock below 10 GeV!
> ToolSvc.myTool           INFO    Trying to initialize, with working point Medium, ...
> ToolSvc.myTool           INFO    Successfully initialized!
> ```
>
> Set the level **before** importing to control what is shown:
>
> ```python
> import logging
> logging.getLogger("atlas").setLevel(logging.WARNING)  # suppress INFO messages
>
> from ColumnarToolWrapperPython import atlascp
> tool = atlascp.MuonEfficiencyScaleFactors("myTool")
> # (no output — INFO suppressed)
>
> tool2 = atlascp.MuonEfficiencyScaleFactors("myTool")
> # Package.AsgTools.ToolStore WARNING asg::ToolStore::put: Tool with name "ToolSvc.myTool" already registered
> # (WARNING still shown; INFO suppressed)
> ```
>
> The level can also be changed after import:
>
> ```python
> logging.getLogger("atlas").setLevel(logging.ERROR)  # suppress warnings too
> logging.getLogger("atlas").setLevel(logging.DEBUG)   # show DEBUG and VERBOSE
> ```
>
> To opt out of the Python bridge entirely and restore the raw C++ stdout printer:
>
> ```python
> from ColumnarToolWrapperPython.logging_bridge import remove_printer
> remove_printer()
> # Output reverts to C++ default stdout format — identical appearance but
> # no longer controllable via Python logging level or handlers.
> ```
>
> ### Custom Logging Configuration
>
> The default handler is `logging.getLogger("atlas").handlers[0]`. To change its format in place:
>
> ```python
> import logging
> logging.getLogger("atlas").handlers[0].setFormatter(
>     logging.Formatter("[%(tool)s] %(levelname)s %(message)s")
> )
> ```
>
> Output:
> ```
> [ToolSvc.myTool] INFO Efficiency type is = RECO
> [ToolSvc.myTool] INFO Successfully initialized!
> [Package.AsgTools.ToolStore] WARNING asg::ToolStore::put: Tool with name "ToolSvc.myTool" already registered
> ```
>
> To replace the handler entirely:
>
> ```python
> import logging, sys
> logger = logging.getLogger("atlas")
> logger.handlers.clear()
> handler = logging.StreamHandler(sys.stderr)
> handler.setFormatter(logging.Formatter("[%(tool)s] %(levelname)s %(message)s"))
> logger.addHandler(handler)
> ```
>
> With timestamp:
>
> ```python
> handler.setFormatter(logging.Formatter(
>     "[%(asctime)s] [%(levelname)s] [%(tool)s] %(message)s",
>     datefmt="%H:%M:%S"
> ))
> ```
>
> ### Rich Logging Integration (Optional)
>
> For pretty colored output with Rich:
>
> ```python
> from rich.logging import RichHandler
>
> class ToolRichHandler(RichHandler):
>     """RichHandler subclass that displays tool names in brackets."""
>     def render_message(self, record, message):
>         tool = getattr(record, "tool", None)
>         if tool:
>             message = f"[{tool}] {message}"
>         return super().render_message(record, message)
>
> # Use it
> handler = ToolRichHandler()
> logger.addHandler(handler)
> ```
>
> ### Message Levels
>
> C++ `MSG::Level` is mapped to Python logging levels:
>
> - `NIL` → `NOTSET`
> - `VERBOSE` → 5 (custom level below logging.DEBUG)
> - `DEBUG` → `DEBUG`
> - `INFO` → `INFO`
> - `WARNING` → `WARNING`
> - `ERROR` → `ERROR`
> - `FATAL` → `CRITICAL`
>
> Control verbosity:
>
> ```python
> logger = logging.getLogger("atlas")
> logger.setLevel(logging.INFO)    # Hide DEBUG and VERBOSE
> logger.setLevel(5)               # Show VERBOSE and above
> logger.setLevel(logging.DEBUG)   # Show all including VERBOSE
> ```
>
> ### Auto-Cleanup
>
> The bridge is automatically removed at Python interpreter shutdown via `atexit`. You do not need to call `remove_printer()` at exit — it is only needed if you want to revert to the C++ stdout printer during a session.
>
> **Note:** `logging_bridge` is not re-exported from the top-level package. Import explicitly: `from ColumnarToolWrapperPython.logging_bridge import remove_printer`.

---

## 1. The problem being solved

ATLAS Combined Performance (CP) tools are C++ objects that use ATLAS's own message-logging system (`MsgStream`, the `ANA_MSG_INFO`/`ANA_MSG_WARNING`/etc. macros, `MSG::Level`). In a normal AnalysisBase C++/PyROOT session, these messages just get printed to stdout in a fixed ATLAS format:

```text
ToolSvc.myTool           INFO    Efficiency type is = RECO
```

When ATLAS tools are driven from Python via `ColumnarToolWrapperPython` (nanobind bindings), those same C++ messages are still emitted by the C++ tool internals — but a Python user has no way to control them with the tool they already know: the standard library `logging` module. They can't set a level, attach handlers, reformat, redirect to a file, filter by tool name, or turn messages into structured log records, because the messages never pass through Python at all — they go straight to `std::cout`.

The logging bridge (`python/logging_bridge.py`) solves this by installing a Python callback as ATLAS's global C++ message printer, so every C++ message — from any tool, from ASG framework code, from anywhere `MsgStream`/`ANA_MSG_*` is used — gets rerouted into a Python `logging.Logger` named `"atlas"`. From that point on, it's a completely normal Python logger: standard handlers, formatters, levels, filters, and third-party integrations (like Rich) all work unmodified.

---

## 2. How ATLAS's C++ messaging is architected

### 2.1 The pieces

| C++ type | File | Role |
|---|---|---|
| `MSG::Level` | `AsgMessaging/MsgLevel.h` | Severity enum: `NIL, VERBOSE, DEBUG, INFO, WARNING, ERROR, FATAL, ALWAYS` |
| `asg::IMessagePrinter` | `AsgMessaging/IMessagePrinter.h` | Abstract interface — one pure-virtual method, `print(MSG::Level, name, text)` |
| `asg::MessagePrinter` | `AsgMessaging/MessagePrinter.h/.cxx` | The default implementation — formats and writes to `std::cout` |
| `asg::MessagePrinterOverlay` | `AsgMessaging/MessagePrinterOverlay.h/.cxx` | RAII class that swaps the active global printer for as long as it's alive |
| `MsgStream` | `AsgMessaging/MsgStream.h/.cxx` | The `<<` stream object tools use (`msg(MSG::INFO) << "text"`); its `doOutput()` is the single call site that invokes the active printer |

### 2.2 `IMessagePrinter` — the whole contract

```cpp
// AsgMessaging/IMessagePrinter.h
namespace asg {
  class IMessagePrinter {
  public:
    virtual ~IMessagePrinter() noexcept = default;
    virtual void print(MSG::Level reqlvl, const std::string& name,
                        const std::string& text) = 0;
  };
}
```

That's the entire interface — one method. Anything that implements `print(level, name, text)` can be "the" message printer. This is deliberately minimal so that swapping it is cheap and the contract is trivial to satisfy from any language binding.

### 2.3 `MessagePrinterOverlay` — how the "hook" actually works

```cpp
// AsgMessaging/Root/MessagePrinterOverlay.cxx (simplified)
namespace asg {
  MessagePrinterOverlay::MessagePrinterOverlay(IMessagePrinter *val_printer) noexcept
    : m_saved(getCurrent()), m_current(val_printer)
  {
    getCurrent() = val_printer;      // swap in the new printer
  }

  MessagePrinterOverlay::~MessagePrinterOverlay() noexcept
  {
    getCurrent() = m_saved;          // restore the previous printer
  }

  IMessagePrinter& MessagePrinterOverlay::current() noexcept
  {
    return *getCurrent();
  }

  IMessagePrinter*& MessagePrinterOverlay::getCurrent() noexcept
  {
    static MessagePrinter defaultPrinter;      // the process-wide default
    static IMessagePrinter *pointer = &defaultPrinter;
    return pointer;                            // the process-wide "current" slot
  }
}
```

Key structural facts for an accurate diagram:

- There is exactly one global slot (`getCurrent()`, a function-local `static IMessagePrinter*`) holding "the currently active printer" for the entire process. It starts out pointing at a default `asg::MessagePrinter` (the stdout formatter).
- `MessagePrinterOverlay` is a classic RAII stack-based swap: constructing it saves the old pointer and installs a new one; destructing it restores the old one. The header comment explicitly documents this is meant to be "placed on the stack" (originally for unit tests).
- It is explicitly documented as not thread-safe — "there is only one MessagePrinter for all threads." A diagram should show a single global, not a per-thread slot.
- Every message emission funnels through exactly one call site:

```cpp
// AsgMessaging/Root/MsgStream.cxx
MsgStream& MsgStream::doOutput() {
   if (m_reqlvl >= m_lvl) {
      asg::MessagePrinterOverlay::current().print(m_reqlvl, name(), this->str());
   }
   this->str("");
   return *this;
}
```

So every `ANA_MSG_INFO`, `msg(MSG::WARNING) <<`, tool-internal logging, ASG framework logging (e.g. `ToolStore`) anywhere in the process — all of it passes through this one line, which dereferences whatever `IMessagePrinter` is currently installed.

### 2.4 Diagram — structure (Mermaid)

```mermaid
classDiagram
    class IMessagePrinter {
        <<interface>>
        +print(level, name, text)
    }
    class MessagePrinter {
        stdout formatter (ATLAS default)
    }
    class MessagePrinterMock {
        gmock test double
    }
    class MessagePrinterErrorCollect {
        collects ERROR+ into a vector
    }
    class PyMessagePrinter {
        wraps a Python callable
    }
    class MessagePrinterOverlay {
        +current() IMessagePrinter
        -getCurrent() IMessagePrinter*  «one global static slot»
    }
    class MsgStream {
        +doOutput()
    }

    IMessagePrinter <|-- MessagePrinter
    IMessagePrinter <|-- MessagePrinterMock
    IMessagePrinter <|-- MessagePrinterErrorCollect
    IMessagePrinter <|-- PyMessagePrinter
    MsgStream --> MessagePrinterOverlay : current().print(...)
    MessagePrinterOverlay --> IMessagePrinter : holds pointer to "current"
```

### 2.5 Diagram — message flow at runtime (Mermaid)

```mermaid
sequenceDiagram
    participant Tool as C++ CP Tool
    participant Stream as MsgStream::doOutput()
    participant Overlay as MessagePrinterOverlay (global slot)
    participant Printer as active IMessagePrinter

    Tool->>Stream: msg(MSG::INFO) << "Efficiency type is = RECO"
    Stream->>Overlay: current()
    Overlay-->>Stream: reference to whichever printer is installed
    Stream->>Printer: print(INFO, "ToolSvc.myTool", text)
    Note over Printer: could be asg::MessagePrinter (stdout),<br/>a gmock mock, an error collector,<br/>or PyMessagePrinter (this project)
```

The Python bridge is architecturally just another implementation of the same one-method interface, swapped in via the same RAII overlay mechanism ATLAS already uses internally for unit testing. Nothing bespoke was invented — the columnar wrapper reuses an existing, general ATLAS extension point.

### 2.6 Other real consumers of this exact mechanism (proof it's a general pattern, not columnar-specific)

Grepping the release tree for `MessagePrinterOverlay` turns up:

- `AsgTesting/MessagePrinterMock.h` — a Google Mock implementation:

```cpp
struct MessagePrinterMock : public IMessagePrinter {
  MOCK_METHOD3(print, void(MSG::Level, const std::string&, const std::string&));
};
```

  used in `AsgExampleTools/test/gt_AsgTool.cxx` to assert, in unit tests, that a tool emits exactly the expected messages at the expected levels:

```cpp
MessagePrinterMock message_printer;
MessagePrinterOverlay overlay(&message_printer);
EXPECT_CALL(message_printer, print(MSG::ERROR, "my_tool", MatchesRegex(".*error text"))).Times(1);
```

- `AsgMessaging::MessagePrinterErrorCollect` — collects only `>= MSG::ERROR` messages into a `std::vector<std::string>`, with `matchesRegex()` / `asString()` helpers, used to assert "did this tool fail the way we expected" without touching stdout at all.
- `xAODBTaggingEfficiency/util/BTaggingEfficiencyToolTester.cxx` — a standalone executable that explicitly constructs `asg::MessagePrinterOverlay msgPrinterOverlay(new asg::MessagePrinter(25))` itself, purely to control the source-name column width, contrasting the `XAOD_STANDALONE` branch (uses the overlay) against the Athena branch (uses `IMessageSvc` instead — see §6).
- `EventLoopTest` — same overlay pattern used in EventLoop's own gtest suite.

So three other implementations of `IMessagePrinter` already exist in the ATLAS codebase (default stdout, gmock, error-collector) before this project added a fourth (Python callback). The Python bridge is not a special case bolted onto columnar tools — it's ATLAS's standard "replace how messages are printed" extension point, reused for a new purpose.

---

## 3. How the Python bridge implements its `IMessagePrinter`

### 3.1 C++ side: `PyMessagePrinter` (`src/NanobindBindings.cxx`)

```cpp
#ifdef XAOD_STANDALONE
struct PyMessagePrinter : public asg::IMessagePrinter {
    nb::callable m_callback;
    explicit PyMessagePrinter(nb::callable cb) : m_callback(std::move(cb)) {}

    void print(MSG::Level lvl, const std::string& name, const std::string& text) override {
        if (!Py_IsInitialized())      // guard against interpreter shutdown
            return;
        nb::gil_scoped_acquire gil;   // C++ may call this off the Python thread
        m_callback(static_cast<int>(lvl), name, text);
    }
};

static std::unique_ptr<PyMessagePrinter> g_printer;
static std::unique_ptr<asg::MessagePrinterOverlay> g_overlay;

void set_printer_from_callable(nb::callable cb) {
    g_printer = std::make_unique<PyMessagePrinter>(std::move(cb));
    g_overlay.reset();
    g_overlay = std::make_unique<asg::MessagePrinterOverlay>(g_printer.get());
}

void clear_printer() {
    g_overlay.reset();   // destructor restores the previous global printer
    g_printer.reset();
}
#endif
```

Two implementation details worth calling out on slides:

1. The overlay lives on the heap, not the C++ stack, via `std::unique_ptr<MessagePrinterOverlay>` held in a module-global. This is a deliberate departure from the "RAII on the stack" idiom the class was designed for (unit tests) — here it needs to persist for the lifetime of the Python session, so it's manually reset/recreated instead of scope-exited.
2. GIL safety: `nb::gil_scoped_acquire gil` is required because C++ tool code can (in principle) call `print()` from contexts where the Python GIL isn't already held. `Py_IsInitialized()` guards against calling into a torn-down interpreter during process shutdown (avoids a segfault on exit).

### 3.2 Bindings exposed to Python (`NanobindBindings.cxx`)

```cpp
#ifdef XAOD_STANDALONE
module.def("set_python_printer", &set_printer_from_callable, nb::arg("callback"));
module.def("set_python_printer", &clear_printer);   // overload: no-arg = reset
#else
// Athena/AthAnalysis: the symbol still exists (no AttributeError) but raises at call time
module.def("set_python_printer", [](nb::args, nb::kwargs) {
    throw std::runtime_error("set_python_printer is only available in standalone builds...");
});
#endif

nb::enum_<MSG::Level>(module, "MsgLevel", nb::is_arithmetic())
    .value("NIL", MSG::NIL).value("VERBOSE", MSG::VERBOSE).value("DEBUG", MSG::DEBUG)
    .value("INFO", MSG::INFO).value("WARNING", MSG::WARNING)
    .value("ERROR", MSG::ERROR).value("FATAL", MSG::FATAL)
    .export_values();
```

`set_python_printer` is compiled conditionally on `XAOD_STANDALONE` — the same macro that gates `IMessagePrinter`/`MessagePrinterOverlay` in AsgMessaging itself (they literally don't exist in Athena/AthAnalysis builds, see §6). The non-standalone overload is a stub that exists purely so Python code doesn't get an `AttributeError` — it raises a clear `RuntimeError` instead, at call time, telling the user exactly why.

Important scoping note: `set_python_printer` is an internal implementation detail used by `logging_bridge.py` to install itself once. It is not part of the documented user-facing API (the README never tells users to call it directly), and end users never need to touch it or write their own `IMessagePrinter`-shaped callback. The user-facing extensibility point is entirely at the Python `logging` layer — see §4.

### 3.3 Python side: `python/logging_bridge.py`

```python
from ColumnarToolWrapperPython.python_tool_handle import set_python_printer, MsgLevel

_LEVEL_MAP = {
    MsgLevel.NIL: logging.NOTSET,
    MsgLevel.VERBOSE: logging.DEBUG - 5,   # custom level 5, below DEBUG(10)
    MsgLevel.DEBUG: logging.DEBUG,
    MsgLevel.INFO: logging.INFO,
    MsgLevel.WARNING: logging.WARNING,
    MsgLevel.ERROR: logging.ERROR,
    MsgLevel.FATAL: logging.CRITICAL,
}

_DEFAULT_FORMAT = "%(tool)-25s%(levelname)-8s%(message)s"  # mimics C++ MessagePrinter layout

def install_printer(name="atlas"):
    logger = logging.getLogger(name)
    if not logger.handlers:
        handler = logging.StreamHandler(sys.stderr)
        handler.setFormatter(logging.Formatter(_DEFAULT_FORMAT))
        logger.addHandler(handler)
    if logger.level == logging.NOTSET:
        logger.setLevel(logging.INFO)
    logger.propagate = False   # don't double-print via root logger

    def printer_callback(level_int, tool_name, text):
        py_level = _LEVEL_MAP.get(level_int, logging.INFO)
        logger.log(py_level, text.rstrip(), extra={"tool": tool_name})

    try:
        set_python_printer(printer_callback)
        atexit.register(remove_printer)
    except RuntimeError:
        # non-standalone build: log created but C++ side not wired up
        logger.debug("C++ message bridge unavailable (not a standalone build); ...")

    return logger

def remove_printer():
    set_python_printer()   # no-arg overload = reset to default stdout printer
```

`printer_callback` is a fixed, internal closure. It is not meant to be swapped out per use case — it exists to do exactly one job: turn every C++ message into a call to `logger.log(...)`. That one line is what converts the C++-facing world (a raw `(level, name, text)` triple) into the Python-facing world (a normal `logging.LogRecord`, flowing through the entire stdlib `logging` machinery). Everything downstream of that line is where the real extensibility lives.

### 3.4 Wiring on package import (`python/__init__.py`)

```python
from ColumnarToolWrapperPython.logging_bridge import install_printer as _install_printer
_install_printer()
```

So the bridge is live the instant `import ColumnarToolWrapperPython` (or `ColumnarToolWrapperPython.atlascp`) runs — no user action required. This matches what the README shows: creating a tool immediately prints via Python `logging`, not raw stdout, from the first line of user code.

---

## 4. The real extensibility point: `logging.Handler` duck typing (no Athena/C++ changes, ever)

Important correction to how this should be framed: the generality of this feature does **not** come from users swapping out the C++-facing `printer_callback` (§3.3) for something else — that would mean users touching `python/logging_bridge.py` or calling the internal `set_python_printer()` binding directly, which is not the supported or documented workflow, and isn't what "duck typing" should highlight here.

The actual, already-shipped, zero-C++-touching extensibility point is one layer up: **Python's `logging.Handler` protocol**. Once a C++ message becomes a `logging.LogRecord` (via the one fixed `printer_callback`), it flows through the completely standard, unmodified `logging` module — and *that* module's handler mechanism is itself duck-typed, not nailed down by a strict ABC. `logging.Logger.callHandlers()` only requires that whatever's registered via `addHandler()` (or appended directly to `logger.handlers`) exposes a `.level` attribute and a `.handle(record)` method — it does not check `isinstance(handler, logging.Handler)`.

Verified live — a bare object, not subclassing `logging.Handler` at all, still works:

```python
import logging

class BareDuckHandler:
    level = logging.INFO
    def handle(self, record):
        print(f"DUCK-TYPED (no logging.Handler subclass!): [{record.tool}] {record.getMessage()}")

logger = logging.getLogger("atlas")
logger.handlers.clear()
logger.addHandler(BareDuckHandler())

from ColumnarToolWrapperPython import atlascp
atlascp.MuonEfficiencyScaleFactors("duckTool")
```

Verified live output:

```text
DUCK-TYPED (no logging.Handler subclass!): [ToolSvc.duckTool] Efficiency type is = RECO
DUCK-TYPED (no logging.Handler subclass!): [ToolSvc.duckTool] JPsi based low pt SF will start to rock below 10 GeV!
DUCK-TYPED (no logging.Handler subclass!): [ToolSvc.duckTool] Trying to initialize, with working point Medium, using calibration release 251211_Preliminary_r24run3
DUCK-TYPED (no logging.Handler subclass!): [ToolSvc.duckTool] Successfully initialized!
```

This is the right "how general is this really" story for the talk: nobody needs to write a new `IMessagePrinter` subclass in C++, nobody needs to modify Athena, and nobody even needs to subclass a Python base class — any object satisfying two informal duck-typed requirements (`.level`, `.handle(record)`) can consume ATLAS C++ tool diagnostics. In practice people do subclass `logging.Handler` (it provides `emit()`/`filter()`/formatting plumbing for free — see the Rich example below), but the *contract* itself is duck-typed, matching the same "minimal interface" philosophy as the C++ `IMessagePrinter` (§2.2), just one abstraction layer higher and entirely on the Python side.

Concretely, all of the following are handlers that can be attached to `logging.getLogger("atlas")` with zero package/Athena changes:

- The shipped default: a plain `logging.StreamHandler` writing to stderr with the ATLAS-like format (`_DEFAULT_FORMAT`), installed automatically.
- `rich.logging.RichHandler` (subclassed one method deep, §6.4) — colorized console output.
- `logging.FileHandler` — a full audit-trail file, independent of what's shown on console (Demo B, §8.5).
- A custom `logging.Handler` subclass that tallies message counts (Demo A, §8.5) — turns the log stream into observability data.
- A handler forwarding to Slack/PagerDuty/Sentry on `WARNING`+ — turns log records into alerts.
- A handler emitting structured JSON lines for an ELK/Loki/Grafana stack.
- The `BareDuckHandler` above — proof that even the "subclass `logging.Handler`" convention is a convenience, not a requirement.

### 4.1 A secondary, lower-level knob that does exist (worth a footnote, not the headline)

Because `set_python_printer()` is exposed on the compiled extension module (`ColumnarToolWrapperPython.python_tool_handle.set_python_printer`), it is technically possible for a user to bypass `logging_bridge.py` entirely and install their own `(level, name, text) -> None` callback directly — still pure Python, no Athena/C++ modification required. This is a real, already-existing capability, not something that would need to be added. But it is an expert-level escape hatch (comparable in spirit to the low-level `PythonToolHandle` API vs. the high-level `Tool`/`atlascp` layers described elsewhere in the README) rather than the intended everyday extensibility mechanism, and it isn't documented or exercised anywhere in the current README. For the talk, this is worth a single footnote at most — the headline generality story is `logging.Handler` duck typing (§4), because that's what's actually documented, shipped, and demonstrated.

---

## 5. Message-level mapping table

| C++ `MSG::Level` | Python `logging` level | Notes |
|---|---|---|
| `NIL` (0) | `NOTSET` (0) | |
| `VERBOSE` (1) | custom `logging.DEBUG - 5` = 5 | Below stdlib `DEBUG`; ATLAS's most verbose tier has no stdlib equivalent, so the bridge invents one |
| `DEBUG` (2) | `DEBUG` (10) | |
| `INFO` (3) | `INFO` (20) | Bridge default level |
| `WARNING` (4) | `WARNING` (30) | |
| `ERROR` (5) | `ERROR` (40) | |
| `FATAL` (6) | `CRITICAL` (50) | |
| `ALWAYS` (7, exists in the C++ `MSG::Level` enum) | not exposed as a `MsgLevel` binding value, not present in `_LEVEL_MAP` | worth flagging as a possible gap/edge case if asked |

Ordering is preserved end-to-end, so `logger.setLevel(...)` behaves exactly like the C++ `MsgStream` threshold check (`m_reqlvl >= m_lvl` in `MsgStream::doOutput()`) — this is why "set the Python level" is a faithful substitute for "set the C++ tool's `OutputLevel` property," without touching any tool configuration.

---

## 6. Why this only works in standalone/AnalysisBase builds (Athena vs. AnalysisBase)

Both `IMessagePrinter`/`MessagePrinterOverlay` (AsgMessaging) and `set_python_printer` (this project) are gated on `#ifdef XAOD_STANDALONE`. In full Athena / AthAnalysis, ATLAS message routing goes through Gaudi's `IMessageSvc` instead — a completely different, Athena-native messaging service (see the `BTaggingEfficiencyToolTester.cxx` `#else` branch, which calls `Athena::getMessageSvc()`). The columnar-tool Python bindings are standalone-only (`ColumnarAnalysis`/`AnalysisBase` releases), so this distinction is real and already handled:

```cpp
// NanobindBindings.cxx, non-standalone branch
module.def("set_python_printer", [](nb::args, nb::kwargs) {
    throw std::runtime_error(
        "set_python_printer is only available in standalone "
        "(AnalysisBase/ColumnarAnalysis) builds, not in Athena/AthAnalysis.");
});
```

and on the Python side, `install_printer()` catches that `RuntimeError` and degrades gracefully — the `"atlas"` logger still exists and is usable for Python-side messages, it's just not receiving C++ tool output:

```python
except RuntimeError:
    logger.debug("C++ message bridge unavailable (not a standalone build); "
                 "C++ tool messages will not be routed through Python logging.")
```

### 6.1 Diagram — Athena vs. AnalysisBase routing (Mermaid)

```mermaid
flowchart TD
    A["C++ tool: msg(MSG::INFO) << text"] --> B{Build flavor}
    B -->|"XAOD_STANDALONE<br/>(AnalysisBase / ColumnarAnalysis)"| C[MessagePrinterOverlay]
    C --> D["Active IMessagePrinter<br/>(default stdout, or PyMessagePrinter)"]
    D --> E["Python logging.Logger 'atlas'<br/>(if bridge installed)"]
    B -->|"Athena / AthAnalysis"| F[Gaudi IMessageSvc]
    F --> G["Athena logging infrastructure<br/>(not reachable from this bridge)"]
```

Slide-worthy nuance: this bridge is a standalone-analysis-only feature by construction, not an oversight — it inherits that constraint directly from AsgMessaging's own `#ifdef XAOD_STANDALONE` boundary around `IMessagePrinter` itself.

---

## 7. Verified live behavior (for slide screenshots / output blocks)

All of the below were executed against the real built package (`source build/x86_64-el9-gcc14-opt/setup.sh`, `venv/bin/python`) in this session.

### 7.1 Default behavior — C++ messages arrive as Python log records

```python
import logging
logging.basicConfig()
from ColumnarToolWrapperPython import atlascp
tool = atlascp.MuonEfficiencyScaleFactors("myTool")
```

Verified live output:

```text
ToolSvc.myTool           INFO    Efficiency type is = RECO
ToolSvc.myTool           INFO    JPsi based low pt SF will start to rock below 10 GeV!
ToolSvc.myTool           INFO    Trying to initialize, with working point Medium, using calibration release 251211_Preliminary_r24run3
ToolSvc.myTool           INFO    Successfully initialized!
```

And confirming it's a real Python logging handler underneath:

```python
>>> logging.getLogger("atlas").handlers
[<StreamHandler <stderr> (NOTSET)>]
```

### 7.2 Suppressing INFO — level control actually works

```python
import logging
logging.getLogger("atlas").setLevel(logging.WARNING)
from ColumnarToolWrapperPython import atlascp
tool = atlascp.MuonEfficiencyScaleFactors("myTool")   # (no output: INFO suppressed)
tool2 = atlascp.MuonEfficiencyScaleFactors("myTool")  # duplicate name -> WARNING, still shown
```

Verified live output (only the WARNING line appears — all four INFO lines from tool construction are gone):

```text
Package.AsgTools.ToolStoreWARNING asg::ToolStore::put: Tool with name "ToolSvc.myTool" already registered
```

(Note: this run's raw output has no space between the 25-char tool-name field and the level — a cosmetic artifact of the fixed-width `%(tool)-25s%(levelname)-8s` format when the tool name is at the field width. Use the padded example from §7.1 for a cleaner slide screenshot.)

### 7.3 Reverting to raw C++ stdout

```python
from ColumnarToolWrapperPython.logging_bridge import remove_printer
remove_printer()
tool = atlascp.MuonEfficiencyScaleFactors("myTool2")
```

Verified live output — identical visual format, but now it's the C++ `asg::MessagePrinter` writing directly to `std::cout`, completely bypassing Python `logging` (no level control, no handlers, nothing after this point is interceptable from Python):

```text
ToolSvc.myTool2          INFO    Efficiency type is = RECO
ToolSvc.myTool2          INFO    JPsi based low pt SF will start to rock below 10 GeV!
ToolSvc.myTool2          INFO    Trying to initialize, with working point Medium, using calibration release 251211_Preliminary_r24run3
ToolSvc.myTool2          INFO    Successfully initialized!
```

### 7.4 Rich integration — colorized, structured console logging

```python
import logging
from rich.logging import RichHandler

class ToolRichHandler(RichHandler):
    """RichHandler subclass that displays tool names in brackets."""
    def render_message(self, record, message):
        tool = getattr(record, "tool", None)
        if tool:
            message = f"[{tool}] {message}"
        return super().render_message(record, message)

logger = logging.getLogger("atlas")
logger.handlers.clear()
logger.addHandler(ToolRichHandler())

from ColumnarToolWrapperPython import atlascp
tool = atlascp.MuonEfficiencyScaleFactors("richTool")
```

Verified live output (Rich renders timestamp, colored level, wrapped message, and — automatically, as part of `RichHandler`'s normal behavior — the Python call-site of the log call on the right margin):

```text
[07/16/26 23:51:09] INFO     [ToolSvc.richTool] Efficiency  logging_bridge.py:122
                             type is = RECO
                    INFO     [ToolSvc.richTool] JPsi based  logging_bridge.py:122
                             low pt SF will start to rock
                             below 10 GeV!
                    INFO     [ToolSvc.richTool] Trying to   logging_bridge.py:122
                             initialize, with working
                             point Medium, using
                             calibration release
                             251211_Preliminary_r24run3
[07/16/26 23:51:10] INFO     [ToolSvc.richTool]             logging_bridge.py:122
                             Successfully initialized!
```

Presentation-worthy nuance: the `logging_bridge.py:122` on the right is where `logger.log(...)` is called inside the bridge, not the original C++ source location of the `ANA_MSG_INFO` call — a good aside for a technical audience, and evidence that this really is "just Python logging records" all the way down (Rich has no special knowledge that these came from C++).

This demonstrates the duck-typed-handler point from §4 in its most visually compelling form: a third-party library that has never heard of ATLAS, AsgTools, or `IMessagePrinter` is rendering C++ tool diagnostics with zero glue code beyond a 5-line `RichHandler` subclass.

---

## 8. Auto-cleanup / lifecycle

- `atexit.register(remove_printer)` is registered the first time `set_python_printer` succeeds, so the C++-side `unique_ptr<MessagePrinterOverlay>` and `unique_ptr<PyMessagePrinter>` are torn down before the Python interpreter finalizes, avoiding a dangling callback into a dead interpreter.
- `PyMessagePrinter::print()` additionally guards with `if (!Py_IsInitialized()) return;` as defense-in-depth (e.g. if some other C++ static destructor emits a message after Python teardown has begun but before the `atexit` hook runs).
- Only one printer can be active at a time (inherent to the overlay design — one global slot); calling `install_printer()` again simply replaces the previous callback.

---

## 9. "Sell it" demos — compelling use cases beyond the README (all verified live)

These go a step past the README's basic level-control examples and are meant to give the audience (including less-technical members) a visceral "oh, that's useful" moment. Each was actually run against the built package this session. Note both demos below plug in via plain `logging.Handler` objects — no C++/Athena code touched, and no use of the §4.1 low-level escape hatch.

### 9.1 Demo A — Free observability: tally C++ messages into a summary table

Big grid/batch jobs construct dozens of CP tools; nobody wants to scroll thousands of lines of INFO spam, but throwing it all away loses useful signal (e.g. "how many times did ToolStore warn about name collisions?"). Because the bridge turns every C++ message into a normal `logging.LogRecord`, a custom `logging.Handler` can accumulate statistics for free, no changes to any C++ tool, no parsing of stdout text:

```python
import logging
from collections import Counter

class TallyHandler(logging.Handler):
    def __init__(self):
        super().__init__()
        self.counts = Counter()
    def emit(self, record):
        tool = getattr(record, "tool", "python")
        self.counts[(tool, record.levelname)] += 1

logger = logging.getLogger("atlas")
tally = TallyHandler()
logger.addHandler(tally)

from ColumnarToolWrapperPython import atlascp
tools = [atlascp.MuonEfficiencyScaleFactors("sfA"),
         atlascp.MuonEfficiencyScaleFactors("sfB"),
         atlascp.MuonEfficiencyScaleFactors("sfB")]  # name collision on purpose

from rich.console import Console
from rich.table import Table
table = Table(title="C++ message tally across this run")
table.add_column("Tool"); table.add_column("Level"); table.add_column("Count", justify="right")
for (tool, level), n in sorted(tally.counts.items()):
    table.add_row(tool, level, str(n))
Console().print(table)
```

Verified live output:

```text
       C++ message tally across this run
┏━━━━━━━━━━━━━━━━━━━━━━━━━━━━┳━━━━━━━━━┳━━━━━━━┓
┃ Tool                       ┃ Level   ┃ Count ┃
┡━━━━━━━━━━━━━━━━━━━━━━━━━━━━╇━━━━━━━━━╇━━━━━━━┩
│ Package.AsgTools.ToolStore │ WARNING │     1 │
│ ToolSvc.sfA                │ INFO    │     4 │
│ ToolSvc.sfB                │ INFO    │     8 │
└────────────────────────────┴─────────┴───────┘
```

This is the "for-free instrumentation" pitch: a monitoring/QA layer for a large analysis job, with zero changes to any C++ tool and about 10 lines of Python.

Aside caught while building this demo, worth a footnote: tool objects that aren't kept alive get garbage-collected — and unregister themselves from `asg::ToolStore` — immediately after construction. The "already registered" WARNING above only fires because `tools` holds a live reference to the first `sfB` while the second is constructed; a version of this same script that doesn't keep the list around silently produces zero collisions. A small, concrete example of Python GC visibly interacting with a C++-side singleton registry.

### 9.2 Demo B — Split routing: full audit trail to disk, warnings-only on the console

A single `logging.Logger` can fan out to multiple handlers, each with its own level and format, so the same C++ message stream can simultaneously produce a terse "did anything go wrong?" console view and a complete forensic log file, with no duplication of tool code:

```python
import logging
logger = logging.getLogger("atlas")
logger.setLevel(logging.DEBUG)          # let everything through the logger

file_handler = logging.FileHandler("atlas_audit.log", mode="w")
file_handler.setLevel(logging.DEBUG)    # file: everything, timestamped
file_handler.setFormatter(logging.Formatter("%(asctime)s %(tool)-20s %(levelname)-8s %(message)s"))
logger.addHandler(file_handler)

console_handler = logging.StreamHandler()
console_handler.setLevel(logging.WARNING)  # console: only problems
console_handler.setFormatter(logging.Formatter("[CONSOLE] %(tool)s: %(message)s"))
logger.addHandler(console_handler)

from ColumnarToolWrapperPython import atlascp
t1 = atlascp.MuonEfficiencyScaleFactors("sfA")
t2 = atlascp.MuonEfficiencyScaleFactors("sfA")  # trigger a real WARNING
```

Verified live output, console (only the one WARNING surfaces):

```text
[CONSOLE] Package.AsgTools.ToolStore: asg::ToolStore::put: Tool with name "ToolSvc.sfA" already registered
```

Verified live output, `atlas_audit.log` (everything, with timestamps):

```text
2026-07-16 23:55:16,382 ToolSvc.sfA          INFO     Efficiency type is = RECO
2026-07-16 23:55:16,382 ToolSvc.sfA          INFO     JPsi based low pt SF will start to rock below 10 GeV!
2026-07-16 23:55:16,382 ToolSvc.sfA          INFO     Trying to initialize, with working point Medium, using calibration release 251211_Preliminary_r24run3
2026-07-16 23:55:16,730 ToolSvc.sfA          INFO     Successfully initialized!
2026-07-16 23:55:16,731 Package.AsgTools.ToolStore WARNING  asg::ToolStore::put: Tool with name "ToolSvc.sfA" already registered
2026-07-16 23:55:16,731 ToolSvc.sfA          INFO     Efficiency type is = RECO
2026-07-16 23:55:16,731 ToolSvc.sfA          INFO     JPsi based low pt SF will start to rock below 10 GeV!
2026-07-16 23:55:16,731 ToolSvc.sfA          INFO     Trying to initialize, with working point Medium, using calibration release 251211_Preliminary_r24run3
2026-07-16 23:55:16,953 ToolSvc.sfA          INFO     Successfully initialized!
```

This is the "quiet grid job, loud on failure" pitch: exactly the pattern people already use for their own Python code (quiet console + verbose log file for post-mortems), now applying uniformly to C++ tool internals too.

### 9.3 Further use-case ideas worth mentioning even without a live demo (all achievable purely via `logging.Handler`, per §4)

- CI/pytest integration: assert on tool behavior by capturing messages into a list — a pure-Python substitute for gmock's `MessagePrinterMock` (§2.6), with none of the C++/gmock boilerplate.
- Alerting: forward `ERROR`/`FATAL` C++ messages to Slack/PagerDuty from a long-running production job, so a mis-configured tool trips a real alert instead of scrolling off a grid-job log nobody reads.
- Structured/JSON logs for a log-aggregation stack (ELK, Loki, Grafana): swap the formatter for one emitting JSON lines (`python-json-logger`, or a custom `Formatter.format()`), and C++ tool diagnostics become searchable, filterable, dashboard-able infrastructure telemetry, no C++ changes.
- Jupyter notebooks: Rich's `RichHandler` (demonstrated live in §7.4) makes interactively exploring tool behavior in a notebook substantially more pleasant than a `MsgStream`-styled wall of monospace text.
- Silence-by-default batch mode: `logger.setLevel(logging.CRITICAL)` for grid submission, decoupling "is this job noisy" from any tool's own `OutputLevel` property, one Python knob controls every tool in the process.

---

## 10. Summary framing for the talk (suggested narrative arc)

1. The problem: C++ tool diagnostics were invisible to Python's logging ecosystem, no levels, no handlers, no redirection, no third-party integrations.
2. The existing ATLAS mechanism: AsgMessaging already has a clean, minimal, single-method interface (`IMessagePrinter`) and a global, swappable "current printer" slot (`MessagePrinterOverlay`), originally built for unit testing (gmock, error collection).
3. The bridge: a fourth `IMessagePrinter` implementation (`PyMessagePrinter`) that forwards every message to one fixed Python callback, exposed via the internal `set_python_printer()` binding, which turns each message into a `logging.LogRecord` on the `"atlas"` logger.
4. The default policy: `logging_bridge.py` auto-installs this on `import ColumnarToolWrapperPython` — zero user action required to get sensible output.
5. The generality: because the messages are now ordinary `logging.LogRecord`s flowing through the ordinary `logging` module, and because that module's handler mechanism is itself duck-typed (any `.level` + `.handle(record)` object works, no ABC required), the real extensibility lives entirely on the Python side, with zero Athena/C++ changes: test capture, tallying/observability, split file+console routing, structured logging, alerting, and Rich console rendering are all one-handler-away.
6. The boundary: standalone/AnalysisBase only, by inheritance from AsgMessaging's own `XAOD_STANDALONE` gate — Athena keeps using Gaudi's `IMessageSvc`, a different mechanism entirely, and the bridge fails loudly (via `RuntimeError`, caught and logged as a debug message) rather than silently in that context.
