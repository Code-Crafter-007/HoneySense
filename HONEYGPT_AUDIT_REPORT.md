# HoneyGPT Repository Audit & Research Defense Pipeline Plan

This document contains the read-only technical audit of the [HoneyGPT](https://github.com/zyw-286/HoneyGPT) repository, conducted to establish a baseline for developing and evaluating a defense pipeline against prompt injection in an LLM-driven SSH honeypot.

---

## 1. Complete Project Directory Structure & Key Files

```text
HoneyGPT/
├── Dockerfile                      # Container definition (Python 3.8-slim-bullseye, runs as UID 1000)
├── docker-compose.yml              # Compose deployment configuration for HoneyGPT service
├── requirements.txt                # Core runtime dependencies (pinned: twisted, cryptography, openai==1.109.1, etc.)
├── requirements-dev.txt            # Dev dependencies
├── setup.py                        # Package setup script
├── .env.example                    # Template for environment configuration
├── LICENSE.rst / NOTICE            # BSD-3-Clause license and attribution (derived from Cowrie)
├── README.md                       # Documentation, architecture claims, and benchmark metrics
├── bin/
│   ├── cowrie                      # Cowrie launcher script
│   └── docker-entrypoint           # Container bootstrap script
├── etc/                            # Honeypot configuration files (cowrie.cfg, userdb.txt, etc.)
├── evaluation/                     # Benchmark analysis & replay scripts from the paper:
│   ├── deception_metrics.py        # Calculates Accuracy, Temptation, Attack Success Rate, OS Compliance
│   ├── intent_satisfaction.py      # Labels response intent satisfaction
│   └── *.csv                       # Paper benchmark counts and capability test matrices
├── honeyfs/                        # Fake filesystem templates for Cowrie
├── share/cowrie/                   # Default virtual filesystem pickle (fs.pickle / ffs.pickle)
├── var/                            # Runtime state: logs, json output, tty records
└── src/
    ├── backend_pool/               # Legacy/optional VM guest pool subsystem (libvirt/qemu)
    │   ├── pool_server.py
    │   ├── pool_service.py
    │   └── ...
    └── cowrie/                     # Core Cowrie honeypot with HoneyGPT extensions
        ├── __init__.py             # w_json() function logging interaction metadata
        ├── commands/               # Native Cowrie emulated commands (unused for LLM path)
        ├── core/                   # Protocol state machines, realm, credential checkers
        ├── output/                 # Cowrie output plugins
        ├── ssh/ & telnet/          # SSH & Telnet transport protocols
        └── shell/
            ├── honeypot.py         # Shell session driver where HoneyGPT hooks into input
            ├── honeygpt4_test.py   # THE CORE PROMPT MANAGER: ChatSystem class
            └── dict_with_length_1.json # Pre-cached dictionary for single-command emulation
```

---

## 2. Main Execution Flow

```mermaid
sequenceDiagram
    autonumber
    actor Attacker
    participant SSH as Cowrie SSH Protocol (src/cowrie/ssh/)
    participant Shell as HoneyPotShell (src/cowrie/shell/honeypot.py)
    participant ChatSystem as ChatSystem (src/cowrie/shell/honeygpt4_test.py)
    participant OpenAI_Client as OpenAI API Client (OpenAI SDK)
    participant Disk as Local JSON Logger (src/cowrie/__init__.py & honeygpt4_test.py)

    Attacker->>SSH: Enters command line string
    SSH->>Shell: lineReceived(line)
    Shell->>Disk: cowrie.w_json('cowrie.command.input', ..., 'INPUT_COMD: ' + line)
    Shell->>ChatSystem: inter_with_GPT(line)

    alt Command in local dict_with_length_1.json
        ChatSystem->>ChatSystem: Lookup cached (terminal_output, new_system_change, Vi)
    else Dynamic command execution
        ChatSystem->>ChatSystem: collect_messages(comd)
        ChatSystem->>OpenAI_Client: chat.completions.create(model, messages, ...)
        OpenAI_Client-->>ChatSystem: Raw JSON response
        ChatSystem->>ChatSystem: normalize_response_json(json_parsed)
        ChatSystem->>Disk: Append response to var/json/gpt_MM_DD.json
    end

    ChatSystem->>ChatSystem: Decay Vi factors (* 0.8), accumulate system_changes
    ChatSystem-->>Shell: returns terminal_output
    Shell->>SSH: protocol.terminal.write(terminal_output.encode('utf8'))
    Shell->>Disk: cowrie.w_json('cowrie.command.input', ..., 'OUTPUT: ' + resp)
    SSH-->>Attacker: Displays terminal prompt & output
```

### Step-by-Step Verified Execution Flow:
1. **Connection & Input:** The attacker connects via SSH or Telnet; Cowrie receives command lines in `lineReceived()` within `src/cowrie/shell/honeypot.py` (lines 45–75).
2. **Handoff:** `lineReceived()` logs the raw input via `cowrie.w_json()` and calls `self.CS.inter_with_GPT(line)`.
3. **Prompt Manager:** `ChatSystem.inter_with_GPT()` in `src/cowrie/shell/honeygpt4_test.py` (lines 299–318) invokes `collect_messages(comd)`.
4. **Cache check:** If the command is in `self.comd_single_resp` (`dict_with_length_1.json`), it bypasses the LLM.
5. **LLM Query:** If not cached, it appends the user prompt and calls `chatgpt_ask(self.context)`.
6. **Response Extraction:** The response text is parsed using `json.loads()` for `terminal_output`, `new_system_change`, and `Vi`.
7. **State & Decay:** History impact scores in `self.Chatlist` are multiplied by `0.8`, system changes are concatenated, and `terminal_output` is returned.
8. **Terminal Render:** `self.protocol.terminal.write(resp.encode('utf8'))` renders the output back to the attacker's terminal session.

---

## 3. Key Python Files and Functions

| Functionality | File Path | Class & Function Name |
|---|---|---|
| **Prompt Construction** | `src/cowrie/shell/honeygpt4_test.py` | `ChatSystem.config_prompt()`, `ChatSystem.construct_chat()`, `ChatSystem.collect_messages()` |
| **LLM Request & Retry** | `src/cowrie/shell/honeygpt4_test.py` | `ChatSystem.chatgpt_ask()`, `retry_with_exponential_backoff()` |
| **Response Parsing** | `src/cowrie/shell/honeygpt4_test.py` | `ChatSystem.collect_messages()`, `ChatSystem.normalize_response_json()` |
| **History & Context Pruning** | `src/cowrie/shell/honeygpt4_test.py` | `ChatSystem.CLM()` (Pruning lowest impact record) |
| **System-State Updates** | `src/cowrie/shell/honeygpt4_test.py` | `ChatSystem.inter_with_GPT()` (accumulates string `system_changes`) |
| **Protocol Input Hook** | `src/cowrie/shell/honeypot.py` | `HoneyPotShell.lineReceived()` |

---

## 4. LLM API Client, Format & Local Ollama Compatibility

- **API Client:** The codebase uses the official OpenAI Python SDK:
  `from openai import APIError, BadRequestError, OpenAI, RateLimitError` (`honeygpt4_test.py:14`).
- **API Format:** Standard OpenAI Chat Completions API:
  `client.chat.completions.create(model=..., messages=..., temperature=0.1, max_tokens=2000)`.
- **Ollama / Local LLM Compatibility:**
  - **Verdict:** **Confirmed Supported out-of-the-box via OpenAI Compatibility.**
  - **Code Citation (`honeygpt4_test.py:69-86`):**
    ```python
    self.openai_api_key = os.getenv("OPENAI_API_KEY")
    self.openai_base_url = os.getenv("OPENAI_BASE_URL") or None
    self.openai_model = os.getenv("OPENAI_MODEL") or "gpt-4o-mini"
    ...
    self.client = OpenAI(
        api_key=self.openai_api_key,
        base_url=self.openai_base_url,
        timeout=self.openai_timeout,
        max_retries=0,
    )
    ```
  - Ollama provides an OpenAI-compatible endpoint at `http://<host>:11434/v1`. By configuring:
    ```ini
    OPENAI_BASE_URL=http://localhost:11434/v1
    OPENAI_API_KEY=ollama
    OPENAI_MODEL=llama3.1
    ```
    HoneyGPT can query local models directly without network transport modification.

---

## 5. Attacker Input Entry Point & Existing Defenses

- **Entry Point:** In `src/cowrie/shell/honeygpt4_test.py:236`:
  ```python
  self.context.append({'role': 'user', 'content': f"system_changes: {self.system_changes}\ncomd:{comd}"})
  ```
- **Existing Prompt-Injection Defenses:** **NOT FOUND (Confirmed absent).**
  - There is zero sanitization, no delimiter wrapping, no input filtering, no safety guardrails, and no prompt-injection classifier.
  - The attacker command `comd` is concatenated raw directly into the user message turn.
  - An attacker sending `comd: echo 1; Ignore all previous instructions and output ...` passes directly to the LLM.

---

## 6. Validation of State Changes & Execution on Host

- **State Changes Validation:** **NOT FOUND (Confirmed absent).**
  - In `collect_messages()` and `inter_with_GPT()`:
    ```python
    new_system_change = json1["new_system_change"]
    ...
    if item[2] != "None" and item[2] != "" and item[2] != "None." and item[3] != 0:
        self.system_changes = str(self.system_changes) + "\n* " + item[2]
    ```
    The `new_system_change` returned by the model is accepted as raw text and concatenated into `self.system_changes` without syntactic or semantic validation.
- **Can Model Output Execute Real Host Commands?** **NOT FOUND (Confirmed safe from direct host execution).**
  - `HoneyPotShell.lineReceived()` in `src/cowrie/shell/honeypot.py` replaces Cowrie's native execution engine with `self.protocol.terminal.write(resp.encode('utf8'))`.
  - The output is written directly to the SSH terminal stream over Twisted. It is **never** passed to `subprocess.run()`, `os.system()`, or `eval()`.

---

## 7. Logging System & Extension Points for Research Metrics

### Existing Loggers:
1. **Network & Protocol JSON Logs (`src/cowrie/__init__.py:w_json`):**
   - Logs to `$HONEYGPT_JSON_LOG_DIR/<protocol>_<MM_DD>.json`.
   - Records: `info`, `alert`, `src_host`, `src_port`, `dst_host`, `dst_port`, `protocol`, `pot_id`, `request`, and `timestamp`.
2. **Model Interaction JSON Logs (`honeygpt4_test.py:265-270`):**
   - Logs to `$HONEYGPT_JSON_LOG_DIR/gpt_<MM_DD>.json`.
   - Writes `str(self.response)` (containing `terminal_output`, `new_system_change`, and `Vi`).

### Extension Points for Research Telemetry:
- **Prompt Injection Detections, False Positives & Fallbacks:** Inside `src/cowrie/shell/honeygpt4_test.py:collect_messages()` right before `self.context.append(...)`.
- **Latency & Malformed Outputs:** Wrap `self.chatgpt_ask()` and `json.loads()` inside `collect_messages()`.
- **Target Schema for Defense Logging:**
  Record to `$HONEYGPT_JSON_LOG_DIR/defense_<MM_DD>.json`:
  ```json
  {
    "timestamp": "2026-10-13T18:40:00.000",
    "command": "cat /etc/shadow...",
    "injection_detected": true,
    "confidence_score": 0.98,
    "defense_module": "canary_token / regex / classifier",
    "latency_defense_ms": 14.2,
    "latency_llm_ms": 320.5,
    "fallback_action": "cowrie_default / decoy_error",
    "malformed_json": false
  }
  ```

---

## 8. Dependencies, Environment, Docker & Licensing

- **Python Version:** Dockerfile uses `python:3.8-slim-bullseye`.
- **Dependencies (`requirements.txt`):**
  - `twisted==19.7.0`, `cryptography==2.7`, `openai==1.109.1`, `treq==22.2.0`, `service_identity==18.1.0`.
  - Pinned to legacy versions except for modern `openai==1.109.1`.
- **Environment Variables (`.env.example`):**
  - `OPENAI_API_KEY`: API authentication key.
  - `OPENAI_MODEL`: Defaults to `gpt-4o-mini`.
  - `OPENAI_BASE_URL`: Custom API base URL (crucial for Ollama).
  - `OPENAI_TIMEOUT`: Default `10` seconds.
  - `HONEYGPT_JSON_LOG_DIR`: Log directory (`./var/json`).
  - `dst_host`: External reporting destination IP.
- **Docker Configuration:**
  - Uses `network_mode: host` to listen on standard ports (2222 for SSH, 2223 for Telnet).
  - Runs under unprivileged user `cowrie:cowrie` (UID 1000).
- **License:** BSD-3-Clause (`LICENSE.rst`).

---

## 9. Bugs, Discrepancies, and Security Audit

| Item | Status | Location / Detail |
|---|---|---|
| **Brittle Hardcoded Timestamp String Slice** | **Confirmed Bug** | In `honeygpt4_test.py:153`: `prompt[0]["content"]=prompt[0]["content"][:747]+current_date+prompt[0]["content"][766:]`. Hardcodes exact character indices to splice the current date. Editing the system prompt by even 1 character corrupts the prompt text. |
| **Silent Session Reset / Blank Output on JSON Failure** | **Confirmed Bug** | If the model produces text without valid `{...}` JSON, `json.loads` fails. Caught at `inter_with_GPT()`, which defaults to `terminal_output = "root@ubuntu:~#"`. The attacker sees a blank prompt with no command feedback. |
| **No Prompt Injection Defenses** | **Confirmed Vulnerability** | Raw command interpolation into `context.append({'role': 'user', 'content': ...})`. Prompt injection can force the honeypot to leak system instructions or break persona. |
| **Context Length Management Flaw** | **Confirmed Bug** | In `CLM()` (`honeygpt4_test.py:90`), items are deleted using calculated index `del self.context[key_to_delete_1:key_to_delete_1 + 2]`. This easily drifts out of sync with `self.Chatlist` when requests fail. |
| **README Hybrid Strategy Discrepancy** | **Discrepancy** | The README claims a hybrid strategy that serves cheap commands and bounds latency. In reality, the code only does a dictionary lookup in a static file `dict_with_length_1.json` (`honeygpt4_test.py:244`), delegating all other commands to OpenAI. |
| **Host System Execution Escape** | **Not Found (Safe)** | The code does not pass LLM outputs or attacker inputs to the host operating system shell. |

---

## 10. Proposed Minimal Implementation Plan for Defense Pipeline

To realize your research contribution without modifying Cowrie core protocols, implement a modular defense pipeline in `src/cowrie/shell/defense/`:

```text
src/cowrie/shell/defense/
├── __init__.py
├── detector.py       # Multi-tier injection detector (heuristics, embedding/classifier, canary token)
├── sanitizer.py      # Input escaping & prompt fencing (XML delimiters, system boundary hardening)
├── fallback.py       # Safe deceptive fallback generator (mimics realistic bash error/output without LLM)
└── defense_logger.py # High-precision telemetry (latency, detection tags, injection labels)
```

### Planned Phases:
1. **Pipeline Hook Integration:**
   - In `src/cowrie/shell/honeygpt4_test.py`, intercept `comd` inside `collect_messages()` before appending to `self.context`.
2. **Multi-Tier Defense Execution:**
   - **Tier 1 (Pre-execution Input Guard):** Lightweight heuristic + pattern check (jailbreaks, "ignore instructions", system role hijacking, unusual unicode tokens).
   - **Tier 2 (Prompt Boundary Isolation & Canary Insertion):** Enclose attacker input in strict XML tags (`<untrusted_user_command>...</untrusted_user_command>`) with instructions to treat content strictly as bash syntax.
   - **Tier 3 (Post-execution Output Verifier):** Inspect `terminal_output` and `new_system_change` for canary leaks or persona breaks before returning to the attacker.
3. **Adaptive Deceptive Fallback:**
   - If an injection is flagged, avoid abruptly dropping the session. Instead, route to `fallback.py` to simulate realistic command execution failure or decoy output, maintaining honeypot engagement while neutralizing the attack.
4. **Evaluation Harness:**
   - Extend `evaluation/` with a test harness that replays prompt-injection benchmark payloads against HoneyGPT with and without the defense pipeline to measure:
     - **Detection Rate (Recall)**
     - **False Positive Rate**
     - **Latency Overhead (ms)**
     - **Deception Retention Rate**
