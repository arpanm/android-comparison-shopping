# Android AI Operator — Complete Build Specification

> **Project:** AI-powered Android agent that autonomously operates Swiggy/Zomato via Accessibility Service + LLM reasoning  
> **Platform:** Android (Kotlin) · Min SDK 26 · Target SDK 35  
> **LLM Backend:** Claude Sonnet 4.6 (primary) · Gemini Flash (fast router) · On-device Gemma/Llama (offline/classification)  
> **Distribution:** APK sideload → Enterprise MDM → Play Store  
> **Version:** COMPLETE — 23 Tasks | All 40 steps from reviewed spec + architectural additions | Built for Claude Code agentic team

---

## ⚠️ What Changed and Why — Full 40-Step Coverage Analysis

Every step from the reviewed `AI_OPERATOR_ANDROID_SPEC.md` was mapped against our architecture. 6 genuine flow-level gaps were found and addressed as new tasks.

### 40-Step Coverage Matrix

| Reviewed Spec Step | Step Title | Coverage in This Spec | Task # |
|---|---|---|---|
| Step 1 | Project Setup | ✅ Full — module structure, Kotlin, Compose | Task 1 setup |
| Step 2 | Core Dependencies | ✅ Full — all deps listed | Tech Stack section |
| Step 3 | Add On-Device Model | ✅ Full — MediaPipe + llama.cpp | Task 15 |
| Step 4 | Chatbot UI | ✅ Full — ActionCards, ProgressCards | Task 17 |
| Step 5 | Intent Understanding | ✅ Full — NL→JSON intent parsing | Task 9 |
| Step 6 | Planner Module | ✅ Full — PlannerAgent, AgentPlan | Task 5 |
| Step 7 | Accessibility Service | ✅ Full — events, tree capture, security | Task 1 |
| Step 8 | UI Tree Extraction | ✅ Full — node attributes, nodeMap | Task 2 |
| Step 9 | UI Tree Compression | ✅ Full — SemanticPruner, HTML serialization | Task 2 |
| Step 10 | Action Prediction | ✅ Full — ExecutorAgent, ElementRanker | Task 5 |
| Step 11 | Action Executor | ✅ Full — tap, type, scroll, wait | Task 6 |
| Step 12 | State Machine | ✅ Full — OrderStateMachine as tracking layer | Task 7 |
| Step 13 | Open Zomato | ✅ Full — AppLauncher, deep links | Task 10 |
| Step 14 | Restaurant Selection Logic | ✅ **NEW** — SelectionEngine with rating/price scoring | **Task 18** |
| Step 15 | Menu Navigation | ✅ **NEW** — price-aware menu traversal | **Task 19** |
| Step 16 | Customization Handling | ✅ **NEW** — spice/size/add-on detection and selection | **Task 20** |
| Step 17 | Popup Handling | ✅ **NEW** — dedicated PopupHandler task (not just on-device) | **Task 21** |
| Step 18 | Cart Monitoring | ✅ **NEW** — CartVerificationEngine | **Task 22** |
| Step 19 | Address Management | ✅ **NEW** — AddressSelectionManager | **Task 23** |
| Step 20 | Checkout Execution | ✅ Full — guardrail layer + payment handoff | Task 6 + Task 23 |
| Step 21 | Live Chat Updates | ✅ Full — ChatAgentBridge, ProgressCards | Task 17 |
| Step 22 | Error Recovery | ✅ Full — 3-retry, loop detection, self-critique | Task 11 |
| Step 23 | Performance Optimization | ✅ Full — pruning, diff, caching, routing | Tasks 2, 5, 14 |
| Step 24 | Safety Controls | ✅ Full — Guardrails, Redaction, payment never auto | Tasks 6, 12 |
| Step 25 | Testing Framework | ✅ Full — unit, integration, manual test cases | Testing section |
| Step 26 | Deployment | ✅ Full — Play Store strategy, sideload guide | Task 13 + Deployment |
| Step 27 | Multi-Model Agent Architecture | ✅ Full — Planner/Executor/Ranker roles | Task 5 |
| Step 28 | Perception Model Integration | ✅ Full — UITreeParser + vision fallback | Tasks 2, 4 |
| Step 29 | Screen Understanding Pipeline | ✅ Full — tree + screenshot merge | Tasks 2, 4 |
| Step 30 | Screenshot Capture | ✅ Full — MediaProjection, resize, compress | Task 4 |
| Step 31 | On-Device Vision Model | ✅ Full — vision fallback via Claude vision | Tasks 4, 15 |
| Step 32 | Element Grounding | ✅ Full — nodeMap: id→node for execution | Task 2 |
| Step 33 | UI Element Ranking | ✅ Full — ElementRanker with 3 scoring factors | Task 5 |
| Step 34 | Advanced Planner Model | ✅ Full — PlannerAgent with AgentPlan JSON | Task 5 |
| Step 35 | Task Decomposition Engine | ✅ Full — PlannerAgent decomposes to 5-8 steps | Task 5 |
| Step 36 | Execution Policy Model | ✅ Full — ExecutorAgent, ModelRouter | Task 5 |
| Step 37 | Action Validation Layer | ✅ Full — ActionResultVerifier, GuardrailChecker | Task 6 |
| Step 38 | Reinforcement Feedback Loop | ✅ Full — outcome logging, UserPreferenceStore | Tasks 7, 16 |
| Step 39 | Memory and Context Store | ✅ Full — UserPreferenceStore, SessionMemory | Task 7 |
| Step 40 | Multi-App Automation Support | ✅ Full — AppAutomationModule interface | Task 10 |

### Rejected from Reviewed Spec (with reasoning)

| Feature | Reason for Rejection |
|---|---|
| All reasoning on-device only | 1B models ~40% task completion vs ~70% cloud. On-device stays as classifier/fallback only |
| Rigid pre-planned step sequences | Every 2025 benchmark confirms static planners are brittle. Dynamic loop is correct |
| State machine as control layer | Used as tracking/observability layer — replacing the LLM loop removes adaptability |
| llama.cpp as sole runtime | Valid tool; documented as alternative, not sole option |

---

## ⚠️ Critical 2026 Policy Changes (Read First)

Before diving into architecture, every developer on this project must understand three platform-level shifts that happened in 2025–2026 that directly affect this app:

**1. Google Play now explicitly prohibits "autonomous" Accessibility use.**
The Play policy states: *"Any use of the Accessibility API that enables an app to autonomously initiate, plan, and execute actions or decisions is strictly prohibited."* This is the exact use case we're building. The only exemption is apps that declare `isAccessibilityTool=true` — reserved for genuine disability-assistance tools. **Implication: Play Store distribution requires a legal and UX strategy, not just documentation.**

**2. Android Advanced Protection Mode (Android 16/17 Canary) will block our service.**
As of Android Canary 2602, Advanced Protection Mode automatically revokes Accessibility Service permissions from any app not declaring `isAccessibilityTool`. While this currently only affects users who opt into maximum security mode, it signals the direction of platform policy.

**3. Android 14+ introduced `ACCESSIBILITY_DATA_PRIVATE_YES`.**
Apps like Swiggy/Zomato's payment screens can tag individual Views with this attribute, making them invisible to non-tool Accessibility Services even when screenshots don't block the tree. This is distinct from `FLAG_SECURE` and requires a different handling strategy.

**Recommended distribution path:** APK sideload (Phase 1) → private enterprise/B2B deployment via MDM (Phase 2) → Play Store with supervised-mode-only framing (Phase 3, requires legal review).

---

## Table of Contents

1. [Project Overview](#1-project-overview)
2. [Requirements](#2-requirements)
3. [High-Level Architecture](#3-high-level-architecture)
4. [Task Breakdown — 23 Tasks](#4-task-breakdown)
   - [Task 1: Project Setup & Accessibility Service Engine](#task-1-project-setup--accessibility-service-engine)
   - [Task 2: UI Tree Parser with Semantic Pruning & Grounding](#task-2-ui-tree-parser-with-semantic-pruning--grounding)
   - [Task 3: Secure Screen Handler](#task-3-secure-screen-handler)
   - [Task 4: Screenshot & Vision Fallback](#task-4-screenshot--vision-fallback)
   - [Task 5: LLM Reasoning — Planner, Executor, Router & Ranker](#task-5-llm-reasoning--planner-executor-router--ranker)
   - [Task 6: Action Executor with Guardrails & Validation](#task-6-action-executor-with-guardrails--validation)
   - [Task 7: Session Memory, State Machine & User Preferences](#task-7-session-memory-state-machine--user-preferences)
   - [Task 8: Overlay UI with Thought Transparency](#task-8-overlay-ui-with-thought-transparency)
   - [Task 9: Goal & Intent Manager](#task-9-goal--intent-manager)
   - [Task 10: App Launcher & Multi-App Module Architecture](#task-10-app-launcher--multi-app-module-architecture)
   - [Task 11: Error Recovery, Retry & Self-Critique](#task-11-error-recovery-retry--self-critique)
   - [Task 12: Sensitive Data Redaction Layer](#task-12-sensitive-data-redaction-layer)
   - [Task 13: Platform Compliance Manager](#task-13-platform-compliance-manager)
   - [Task 14: Screen Diff & Deduplication Engine](#task-14-screen-diff--deduplication-engine)
   - [Task 15: On-Device LLM Layer — MediaPipe & llama.cpp](#task-15-on-device-llm-layer--mediapipe--llamacpp)
   - [Task 16: Agent Observability & Tracing](#task-16-agent-observability--tracing)
   - [Task 17: Chatbot UI with Action & Progress Cards](#task-17-chatbot-ui-with-action--progress-cards)
   - [Task 18: Restaurant Selection Engine](#task-18-restaurant-selection-engine)
   - [Task 19: Menu Navigation & Item Selection](#task-19-menu-navigation--item-selection)
   - [Task 20: Customization Handler](#task-20-customization-handler)
   - [Task 21: Popup & Interruption Handler](#task-21-popup--interruption-handler)
   - [Task 22: Cart Verification Engine](#task-22-cart-verification-engine)
   - [Task 23: Address & Checkout Manager](#task-23-address--checkout-manager)
5. [Full Pipeline Sequence Diagram](#5-full-pipeline-sequence-diagram)
6. [Data Models](#6-data-models)
7. [API Contracts](#7-api-contracts)
8. [Permissions & Security](#8-permissions--security)
9. [Testing Strategy](#9-testing-strategy)
10. [Cost & Performance Optimization](#10-cost--performance-optimization)
11. [Deployment Plan](#11-deployment-plan)


---


## 1. Project Overview

### What It Does
An Android app that acts as an **AI agent overlay**. The user states a goal (e.g., "Order 2 Chicken Biryanis from Behrouz on Swiggy under ₹800") and the agent:
1. Opens Swiggy/Zomato
2. Reads the current screen using the Accessibility Service
3. Applies semantic pruning to reduce token usage by ~50%
4. Sends clean screen state + goal to Claude (or a cheaper model for simple steps)
5. Receives the next action to take
6. Checks if the action is "high-stakes" (payment, confirm order) → shows approval dialog
7. Executes the action (tap, type, scroll)
8. Loops until goal is achieved or a secure/blocked screen is detected

### Key Differentiators (v3 FINAL)
- **Semantic Pruning** in parser cuts token cost 48–55% per step
- **Secure Screen Handler** — gracefully manages `FLAG_SECURE`, `ACCESSIBILITY_DATA_PRIVATE_YES`, and Advanced Protection Mode
- **Guardrail layer** blocks auto-execution of all financial/confirm actions
- **Thought Transparency** in overlay — user sees *why* the AI is clicking something
- **Model Router** — cheap fast model for navigation, Claude Sonnet only for complex reasoning
- **Sensitive Data Redactor** — zero PII reaches the LLM API
- **Compliance Manager** — runtime detection of Android version and policy restrictions
- **Screen Diff Engine** — skips redundant LLM calls when screen hasn't meaningfully changed *(v3 NEW)*
- **On-Device LLM Layer** — Gemma 3 1B on-device for popup detection, routing decisions, offline privacy *(v3 NEW)*
- **Agent Observability** — full per-step tracing with cost, latency, confidence, and failure analysis *(v3 NEW)*

---

## 2. Requirements

### 2.1 Functional Requirements

| ID | Requirement | Priority | v2 Change |
|----|-------------|----------|-----------|
| FR-01 | User can specify a natural language food ordering goal | P0 | — |
| FR-02 | App reads Swiggy/Zomato UI using Accessibility Service | P0 | — |
| FR-03 | LLM determines next UI action from screen state + goal | P0 | — |
| FR-04 | App executes tap, scroll, type, back, home autonomously | P0 | — |
| FR-05 | Floating overlay shows status, step log, pause/stop controls | P0 | Enhanced with thought transparency |
| FR-06 | Session history maintained across all steps | P0 | — |
| FR-07 | Screenshot-based fallback when accessibility tree is insufficient | P1 | — |
| FR-08 | Mandatory user approval before financial/confirm actions | P0 | **NEW — Guardrail** |
| FR-09 | Agent detects task completion and notifies user | P1 | — |
| FR-10 | Agent detects secure screens and switches to text-only reasoning | P0 | **NEW** |
| FR-11 | Retry logic with alternative approaches on failure | P1 | — |
| FR-12 | Support for Swiggy and Zomato | P1 | — |
| FR-13 | Semantic pruning of UI tree before sending to LLM | P0 | **NEW — Cost critical** |
| FR-14 | Sensitive data (OTP, CVV, passwords) redacted before LLM | P0 | **NEW — Security critical** |
| FR-15 | Model routing: fast model for nav, Sonnet for reasoning | P1 | **NEW** |
| FR-16 | Compliance check on startup for Android version/policy state | P1 | **NEW** |
| FR-17 | Logs exported for debugging | P2 | — |

### 2.2 Non-Functional Requirements

| ID | Requirement | Target |
|----|-------------|--------|
| NFR-01 | LLM response time (Sonnet) | < 3 sec/step |
| NFR-02 | LLM response time (fast model) | < 1 sec/step |
| NFR-03 | UI tree parsing + pruning time | < 250ms |
| NFR-04 | Action execution accuracy | > 85% |
| NFR-05 | Task completion rate | > 70% |
| NFR-06 | Token reduction via pruning | ≥ 48% vs unpruned baseline |
| NFR-07 | Memory footprint | < 150MB active |
| NFR-08 | API cost per simple order | < ₹4 |
| NFR-09 | Zero PII/credentials sent to LLM | 100% — non-negotiable |
| NFR-10 | Duplicate/transition screens skipped without LLM call | > 30% of steps saved *(v3)* |
| NFR-11 | On-device popup classification latency | < 50ms *(v3)* |
| NFR-12 | Per-step trace data available in observability dashboard | 100% of production sessions *(v3)* |

### 2.3 Technical Stack

| Layer | Technology |
|-------|-----------|
| Language | Kotlin 2.0 |
| Architecture | MVVM + Clean Architecture |
| DI | Hilt |
| Async | Kotlin Coroutines + StateFlow |
| Networking | Retrofit + OkHttp |
| Storage | Room DB + EncryptedSharedPreferences |
| UI | Jetpack Compose |
| Primary LLM | Claude Sonnet 4.6 (`claude-sonnet-4-6`) |
| Fast LLM | Gemini 2.5 Flash or Claude Haiku 4.5 |
| On-Device LLM | Gemma 3 1B via Google AI Edge (MediaPipe) *(v3)* |
| Observability | Langfuse self-hosted / OpenTelemetry *(v3)* |
| Min SDK | Android 8.0 (API 26) |
| Target SDK | Android 15 (API 35) |

### 2.4 Android Permissions Required

```xml
<uses-permission android:name="android.permission.BIND_ACCESSIBILITY_SERVICE" />
<uses-permission android:name="android.permission.SYSTEM_ALERT_WINDOW" />
<uses-permission android:name="android.permission.FOREGROUND_SERVICE" />
<uses-permission android:name="android.permission.FOREGROUND_SERVICE_SPECIAL_USE" />
<uses-permission android:name="android.permission.INTERNET" />
<uses-permission android:name="android.permission.RECEIVE_BOOT_COMPLETED" />
<uses-permission android:name="android.permission.MEDIA_PROJECTION" />
```

---

## 3. High-Level Architecture

```
┌──────────────────────────────────────────────────────────────────────────┐
│                            USER LAYER                                    │
│   Goal Input UI  │  Overlay HUD (Thought Transparency)  │  Approval UI  │
│                                        + Debug Panel (v3)                │
└──────────────────────────────────────────────────────────────────────────┘
                                  │ Goal
                                  ▼
┌──────────────────────────────────────────────────────────────────────────┐
│                        AGENT ORCHESTRATOR                                │
│  Goal Manager → Compliance Check → Step Loop → Completion Check         │
└──────────────────────────────────────────────────────────────────────────┘
       │                                           │
       ▼                                           ▼
┌──────────────────────┐               ┌─────────────────────────────────┐
│   PERCEPTION LAYER   │               │         ACTION LAYER            │
│                      │               │                                 │
│  AccessibilityService│               │  ActionExecutor                 │
│  UITreeParser        │               │  ├── GuardrailChecker           │
│  SemanticPruner      │               │  ├── GestureDispatcher          │
│  ScreenDiffEngine ◄──┼── v3 NEW      │  └── ActionResultVerifier       │
│  SecureScreenHandler │               │                                 │
│  ScreenshotEngine    │               └─────────────────────────────────┘
│  SensitiveDataRedact │
└──────────────────────┘
       │ Pruned + Diffed + Redacted Screen State
       ▼
┌──────────────────────────────────────────────────────────────────────────┐
│                     ON-DEVICE PRE-PROCESSING (v3 NEW)                    │
│  OnDevicePopupClassifier → dismiss trivial popups without API call       │
│  OnDeviceComplexityClassifier → routing hint for ModelRouter             │
│  OnDeviceFullReasoner → offline fallback if no network                   │
└──────────────────────────────────────────────────────────────────────────┘
       │ (if cloud reasoning needed)
       ▼
┌──────────────────────────────────────────────────────────────────────────┐
│                        REASONING LAYER                                   │
│                                                                          │
│  ModelRouter → PromptBuilder → [Claude Sonnet | Gemini Flash] →         │
│  ResponseParser → AgentAction                                            │
│                                                                          │
└──────────────────────────────────────────────────────────────────────────┘
       │
       ▼
┌──────────────────────────────────────────────────────────────────────────┐
│                  OBSERVABILITY LAYER (v3 NEW)                            │
│  ObservabilityTracer → TraceBuffer → Room DB → Langfuse/OTEL export     │
└──────────────────────────────────────────────────────────────────────────┘
       │
       ▼
┌──────────────────────────────────────────────────────────────────────────┐
│                       PERSISTENCE LAYER                                  │
│   Room DB (Sessions, Steps, Traces)  │  EncryptedSharedPrefs (API Keys) │
└──────────────────────────────────────────────────────────────────────────┘
```

### Architecture Principles
- **Unidirectional data flow**: Screen → Perception → Reasoning → Action → New Screen
- **Security by default**: Redaction runs before anything leaves the device
- **Fail-safe**: On any unrecoverable error, agent stops and hands off to human
- **Cost-aware**: Model routing + semantic pruning minimize API spend per step
- **Compliance-first**: Platform policy checked at startup and monitored at runtime

---

## 4. Task Breakdown

---

### Task 1: Accessibility Service Engine

#### Description
Long-running `AccessibilityService` that listens to UI events across target apps, emits screen-change events, and provides the foundational capture interface for all downstream tasks.

#### Requirements
- Survive target app process death
- Emit events on `TYPE_WINDOW_STATE_CHANGED` and `TYPE_WINDOW_CONTENT_CHANGED`
- Filter to monitored packages only (Swiggy, Zomato — configurable)
- Detect when service is disabled by Android's Advanced Protection Mode and alert user
- Detect `FLAG_SECURE` on the active window before dispatching ScreenChangedEvent

#### Workflow

```
App Launched
     │
     ▼
ComplianceManager.runChecks() → AgentMode determined
     │
     ▼
Request BIND_ACCESSIBILITY_SERVICE → User enables in Settings
     │
     ▼
AgentAccessibilityService.onServiceConnected()
     │
     ├─── Register event listeners
     ├─── Start UITreeCaptureManager
     └─── Notify AgentOrchestrator: SERVICE_READY

─── During Execution ──────────────────────────────────────────

AccessibilityEvent received
     │
     ▼
Filter: package in [swiggy, zomato]?
     │
     ├── No → Ignore
     └── Yes
          │
          ├── WindowSecurityDetector.detect() → SecureScreenClass
          └── Emit ScreenChangedEvent(packageName, secureClass, timestamp)
```

#### Secure Window Detection

```kotlin
fun detectWindowSecurity(service: AccessibilityService): SecureScreenClass {
    // Check FLAG_SECURE on active window
    val windows = service.windows ?: return SecureScreenClass.NORMAL
    val isSecure = windows.any { window ->
        window.isActive && isWindowFlagSet(window, WindowManager.LayoutParams.FLAG_SECURE)
    }
    if (isSecure) return SecureScreenClass.PARTIAL_SECURE

    // Check ACCESSIBILITY_DATA_PRIVATE_YES (Android 14+)
    if (Build.VERSION.SDK_INT >= Build.VERSION_CODES.UPSIDE_DOWN_CAKE) {
        val root = service.rootInActiveWindow ?: return SecureScreenClass.NORMAL
        if (hasPrivateDataNodes(root)) return SecureScreenClass.PRIVATE_FIELDS
    }

    return SecureScreenClass.NORMAL
}
```

#### Configuration XML

```xml
<!-- res/xml/accessibility_service_config.xml -->
<accessibility-service
    android:accessibilityEventTypes="typeWindowStateChanged|typeWindowContentChanged"
    android:accessibilityFeedbackType="feedbackGeneric"
    android:accessibilityFlags="flagReportViewIds|flagRetrieveInteractiveWindows"
    android:canPerformGestures="true"
    android:canRetrieveWindowContent="true"
    android:notificationTimeout="100"
    android:packageNames="in.swiggy.android,com.application.zomato" />
```

> **Do NOT set `isAccessibilityTool="true"`** unless the app genuinely qualifies as a disability assistance tool. Falsely declaring this attribute risks permanent developer account suspension per Play Store policy.

#### Files to Create
```
app/src/main/java/com/rupantar/agent/
└── service/
    ├── AgentAccessibilityService.kt
    ├── ServiceConnectionManager.kt
    ├── ServiceEventBus.kt
    └── WindowSecurityDetector.kt
res/xml/
    └── accessibility_service_config.xml
```

---

### Task 2: UI Tree Parser with Semantic Pruning

#### Description
Converts raw `AccessibilityNodeInfo` trees into clean, LLM-readable HTML-style strings. The critical v2 addition is **Semantic Pruning** — removing non-actionable nodes before serialization to reduce token consumption by 48–55%, validated by UIFormer research (Dec 2025).

#### Requirements
- Parse full node tree recursively
- **Semantic Pruner**: discard invisible, decorative, container-only, and duplicate-state nodes
- Keep only leaf nodes with text + interactive containers (buttons, inputs, scrollers)
- Merge nodes that lead to the same screen state (AutoDroid's "Operation-based" approach)
- Assign sequential integer IDs to interactive nodes only
- Output < 1500 tokens for typical Swiggy/Zomato screens
- Produce `nodeMap: Map<Int, AccessibilityNodeInfo>` for action execution

#### Pruning Decision Logic

```
For each node in DFS traversal:
     │
     ├── isVisibleToUser = false?                   → PRUNE
     ├── isEnabled = false?                         → PRUNE
     ├── text AND contentDescription both empty?
     │     AND not clickable/focusable/scrollable?  → PRUNE (decorator/container)
     ├── Duplicate text + same type as sibling?     → PRUNE (merge into one)
     ├── isClickable OR isFocusable OR isScrollable → KEEP + assign ID
     └── Has meaningful text, is leaf node          → KEEP (p tag, no ID)
```

#### HTML Output: Before vs After Pruning

**Before pruning (~4,800 tokens for Swiggy home):**
```html
<FrameLayout bounds=[0,0][1080,2340]>
  <LinearLayout bounds=[0,0][1080,2340]>
    <ConstraintLayout bounds=[0,56][1080,200]>
      <ImageView contentDescription="Swiggy Logo" bounds=[40,80][200,160]/>
      <TextView text="" bounds=[0,0][0,0] visibility=GONE/>
      <FrameLayout bounds=[800,60][1040,190]>
        <ImageButton contentDescription="Cart" clickable=true/>
      </FrameLayout>
    </ConstraintLayout>
    <!-- 200+ more container nodes... -->
```

**After pruning (~720 tokens, ~85% reduction in this example, 48–55% average):**
```html
<button id=1 position=top-right>Cart (0 items)</button>
<button id=2 position=top-left>Address: Hitech City, Hyderabad</button>
<input id=3 placeholder="Search for restaurants and food"/>
<button id=4>Offers · Up to 60% off</button>
<button id=5>Pure Veg</button>
<scroller id=6 direction=vertical>
  <button id=7>Behrouz Biryani · 4.1★ · 30 min · ₹350 avg</button>
  <button id=8>McDonald's · 4.3★ · 25 min · ₹200 avg</button>
  <button id=9>Domino's Pizza · 4.0★ · 35 min · ₹300 avg</button>
</scroller>
```

#### Low-Level Components

```kotlin
class SemanticPruner {
    fun shouldKeep(node: AccessibilityNodeInfo): Boolean {
        if (!node.isVisibleToUser) return false
        if (!node.isEnabled) return false

        val hasText = !node.text.isNullOrBlank() ||
                      !node.contentDescription.isNullOrBlank()
        val isInteractive = node.isClickable || node.isFocusable || node.isScrollable
        val isLeaf = node.childCount == 0

        return isInteractive || (hasText && isLeaf)
    }

    // Merge equivalent sibling nodes (e.g., 30 identical "Add" buttons)
    fun mergeEquivalentNodes(nodes: List<HTMLNode>): List<HTMLNode> {
        return nodes.distinctBy { "${it.tag}:${it.text.take(40)}" }
    }
}

data class ParsedScreen(
    val htmlRepresentation: String,
    val nodeMap: Map<Int, AccessibilityNodeInfo>,
    val activePackage: String,
    val screenTitle: String,
    val secureClass: SecureScreenClass,
    val isWebView: Boolean,
    val rawNodeCount: Int,
    val prunedNodeCount: Int,
    val timestamp: Long
)
```

#### Files to Create
```
app/src/main/java/com/rupantar/agent/
└── perception/
    ├── UITreeParser.kt
    ├── SemanticPruner.kt
    ├── HTMLNode.kt
    ├── HTMLSerializer.kt
    └── ParsedScreen.kt
```

---

### Task 3: Secure Screen Handler (NEW)

#### Description
Handles situations where the agent encounters a screen it cannot fully see or safely interact with. This is a new task driven by two distinct Android security mechanisms not addressed in v1.

#### The Three Secure Screen Scenarios

| Scenario | Mechanism | Agent Strategy |
|----------|-----------|----------------|
| Payment page screenshot blocked | `FLAG_SECURE` | Use text-only tree reasoning; disable vision fallback |
| Sensitive fields hidden from accessibility | `ACCESSIBILITY_DATA_PRIVATE_YES` (Android 14+) | Mark affected nodes as REDACTED; pause if action requires them |
| Service permission revoked by OS | Advanced Protection Mode (Android 16+) | Show user alert; offer degraded/manual mode |

#### Screen Classification

```kotlin
enum class SecureScreenClass {
    NORMAL,           // Proceed as usual
    PARTIAL_SECURE,   // FLAG_SECURE but tree still readable — text-only reasoning
    FULL_BLACKOUT,    // FLAG_SECURE + sparse tree — human handoff required
    PRIVATE_FIELDS,   // ACCESSIBILITY_DATA_PRIVATE_YES nodes — partial human input
    SERVICE_REVOKED   // Advanced Protection Mode disabled the service
}

data class SecureScreenResult(
    val classification: SecureScreenClass,
    val affectedNodeIds: List<Int> = emptyList(),
    val humanHandoffReason: String? = null,
    val canProceedAutonomously: Boolean
)
```

#### Workflow

```
ScreenChangedEvent received
     │
     ▼
SecureScreenHandler.classify(parsedScreen)
     │
     ├─── PARTIAL_SECURE (FLAG_SECURE, tree has 5+ nodes)?
     │      └── Text-only reasoning; screenshot fallback disabled
     │
     ├─── FULL_BLACKOUT (FLAG_SECURE + < 5 nodes)?
     │      └── Pause → show overlay: "Payment screen. Please complete manually."
     │
     ├─── PRIVATE_FIELDS (ACCESSIBILITY_DATA_PRIVATE_YES)?
     │      └── Mark node IDs as REDACTED in HTML
     │           If required action targets redacted node → pause for human
     │
     ├─── SERVICE_REVOKED (Advanced Protection Mode)?
     │      └── Stop session → show persistent alert:
     │           "Android's security mode has disabled screen access.
     │            Disable Advanced Protection Mode to continue."
     │
     └─── NORMAL → Pass through to standard pipeline
```

#### Pre-mapped Secure Screens (Swiggy/Zomato)

```kotlin
val KNOWN_SECURE_SCREENS = mapOf(
    "in.swiggy.android" to listOf("Payment", "Enter UPI PIN", "Enter OTP"),
    "com.application.zomato" to listOf("Payment Gateway", "Card Details", "UPI Payment")
)
```

#### Files to Create
```
app/src/main/java/com/rupantar/agent/
└── perception/
    ├── SecureScreenHandler.kt
    ├── SecureScreenClass.kt
    └── SecureScreenResult.kt
```

---

### Task 4: Screenshot & Vision Fallback

#### Description
When the accessibility tree is genuinely sparse (not due to security), capture a screenshot and use Claude's vision capability to visually understand the screen.

> **Critical v2 change:** Vision fallback is now blocked on any screen classified as `PARTIAL_SECURE`, `FULL_BLACKOUT`, or `PRIVATE_FIELDS` to avoid sending a black image (wasting tokens) or inadvertently capturing sensitive screen regions.

#### Activation Criteria

```kotlin
fun shouldUseVisionFallback(parsed: ParsedScreen): Boolean {
    if (parsed.secureClass != SecureScreenClass.NORMAL) return false  // never on secure screens
    if (parsed.isWebView) return true                                  // WebViews often have sparse trees
    return parsed.prunedNodeCount < 5
}
```

#### Performance Benchmark Note
Research from the 2025 mobile AI agent benchmark study shows that vision-only approaches like AppAgent have 3x higher latency (180s vs 57s per task) and significantly higher token costs vs accessibility-tree-first approaches. Use vision as a true last resort.

#### Files to Create
```
app/src/main/java/com/rupantar/agent/
└── perception/
    ├── ScreenshotEngine.kt
    ├── MediaProjectionCoordinator.kt
    └── VisionFallbackHandler.kt
```

---

### Task 5: LLM Reasoning Layer — Planner + Router + Ranker *(updated v4)*

#### Description
The reasoning brain, now formalized as three distinct roles following the **manager-executor pattern** validated by DroidRun (ranked #1 on AndroidWorld benchmark, 2025) and DroidAgent research. A **Planner** generates a high-level task strategy once per goal. An **Executor** picks the single next action per step using the current screen. A **Ranker** resolves ambiguity when multiple elements match the goal.

#### Why the Planner/Executor Split Matters

The reviewed spec proposed a rigid pre-defined sequence (open → search → select → checkout). This is brittle — if Swiggy shows an offer modal on launch, the sequence breaks. The correct approach, validated by every 2025 mobile agent benchmark, is:
- **Planner** (Sonnet, once per task): generates a flexible 5–8 step strategy that can be revised
- **Executor** (Flash/Haiku per step): picks the next single action given the current screen reality
- **Self-critique** (every 3 steps, Task 11): checks if plan is still valid

```kotlin
// Two-tier agent roles
enum class AgentRole {
    PLANNER,    // high-level goal decomposition — runs once
    EXECUTOR    // per-step action selection — runs every step
}
```

#### Planner Prompt (runs once at session start, always Sonnet)

```
You are a task planner for a food delivery app agent.
Given the user goal, generate a flexible 5-8 step strategy.
Steps describe WHAT to achieve, not HOW (no element IDs, no specific button names).
The executor will handle screen-level specifics.

Goal: Order 2 Chicken Biryani from Behrouz Biryani under ₹800 on Swiggy

Return JSON:
{
  "plan": [
    "Navigate to Behrouz Biryani restaurant",
    "Find Chicken Biryani items within ₹400 each",
    "Add 2 portions to cart",
    "Verify cart total is under ₹800",
    "Proceed to checkout for human confirmation"
  ],
  "success_criteria": "Cart shows 2x Chicken Biryani, total under ₹800",
  "abort_conditions": ["No Chicken Biryani available", "Minimum order exceeds budget"]
}
```

#### Executor Prompt (per step, model-routed)

Same as existing prompt structure with one addition:
```
Current plan step: [N of M] — "{current_plan_step}"
Remaining plan: [{future_steps}]

Focus on completing the current plan step. Deviate only if screen state makes it impossible.
```

#### UI Element Relevance Ranker

When the accessibility tree contains multiple candidate elements that could satisfy the current plan step (e.g. 3 different "Add" buttons next to different menu items), the Ranker scores them before the Executor decides.

```kotlin
class ElementRanker {
    fun rank(
        candidates: List<AccessibilityNodeInfo>,
        goal: String,
        currentPlanStep: String
    ): List<RankedElement> {
        return candidates.map { node ->
            val score = computeScore(node, goal, currentPlanStep)
            RankedElement(node, score)
        }.sortedByDescending { it.score }
    }

    private fun computeScore(
        node: AccessibilityNodeInfo,
        goal: String,
        planStep: String
    ): Float {
        val text = (node.text?.toString() ?: "") + (node.contentDescription?.toString() ?: "")
        
        // Factor 1: Text similarity to goal keywords (0.0–0.5)
        val goalKeywords = goal.lowercase().split(" ")
        val textSimilarity = goalKeywords.count { text.lowercase().contains(it) }
            .toFloat() / goalKeywords.size * 0.5f

        // Factor 2: Position on screen — prefer center/top elements (0.0–0.2)
        val bounds = Rect()
        node.getBoundsInScreen(bounds)
        val verticalPosition = 1.0f - (bounds.centerY().toFloat() / Resources.getSystem().displayMetrics.heightPixels)
        val positionScore = verticalPosition * 0.2f

        // Factor 3: Clickability bonus (0.0–0.3)
        val clickBonus = if (node.isClickable) 0.3f else 0.0f

        return goalKeywords + positionScore + clickBonus
    }
}

data class RankedElement(
    val node: AccessibilityNodeInfo,
    val relevanceScore: Float
)
```

#### Model Routing Decision (unchanged from v3, with Planner addition)

```kotlin
class ModelRouter {
    fun selectTier(ctx: ReasoningContext): ModelTier = when {
        ctx.role == AgentRole.PLANNER    -> ModelTier.SONNET   // always Sonnet for planning
        ctx.needsComparison              -> ModelTier.SONNET
        ctx.previousActionFailed         -> ModelTier.SONNET
        ctx.screenNodeCount > 8          -> ModelTier.SONNET
        ctx.stepCount > 15               -> ModelTier.SONNET
        ctx.isPartialSecureScreen        -> ModelTier.SONNET
        else                             -> ModelTier.FAST
    }
}
```

#### Files to Create
```
app/src/main/java/com/rupantar/agent/
└── reasoning/
    ├── LLMReasoningEngine.kt
    ├── PlannerAgent.kt           ← NEW v4
    ├── ExecutorAgent.kt          ← NEW v4 (split from LLMReasoningEngine)
    ├── ElementRanker.kt          ← NEW v4
    ├── RankedElement.kt          ← NEW v4
    ├── AgentPlan.kt              ← NEW v4
    ├── ModelRouter.kt
    ├── ReasoningContext.kt
    ├── PromptBuilder.kt
    ├── ClaudeApiClient.kt
    ├── GeminiApiClient.kt
    ├── ResponseParser.kt
    └── AgentAction.kt
```

#### Description
The reasoning brain. Builds prompts, routes to the right model tier, and parses structured action responses. The v2 addition is a **Model Router** that uses a cheap/fast model for simple navigation steps and escalates to Claude Sonnet only for complex reasoning.

#### Model Routing Decision

```
Evaluate current step context:
     │
     ├── FAST tier criteria (Gemini Flash / Claude Haiku ~₹0.10/step):
     │     - Parsed screen has ≤ 8 interactive nodes
     │     - Last 2 steps were successful taps/scrolls
     │     - Goal requires no comparison or budget evaluation
     │     - Screen type matches a known template (search, scroll, tap restaurant)
     │
     └── SONNET tier criteria (Claude Sonnet ~₹0.40/step):
           - Goal requires multi-item comparison or budget evaluation
           - Previous action failed → recovery reasoning needed
           - PARTIAL_SECURE screen → careful text-only reasoning required
           - Step count > 15 → potential loop analysis
           - Cart review or multi-item management
```

```kotlin
class ModelRouter {
    fun selectTier(ctx: ReasoningContext): ModelTier = when {
        ctx.needsComparison           -> ModelTier.SONNET
        ctx.previousActionFailed      -> ModelTier.SONNET
        ctx.screenNodeCount > 8       -> ModelTier.SONNET
        ctx.stepCount > 15            -> ModelTier.SONNET
        ctx.isPartialSecureScreen     -> ModelTier.SONNET
        else                          -> ModelTier.FAST
    }
}
```

#### Prompt Structure

```
SYSTEM (sent once, cached with ephemeral cache_control):
You are an AI agent operating a food delivery app on Android.
You receive the current app screen as compressed HTML and must return
the SINGLE next action toward achieving the user's goal.

Rules:
- Only reference element IDs present in the current HTML
- For financial/confirm actions, always set requires_approval=true
- If goal is achieved: {"action": "TASK_COMPLETE"}
- If human input needed: {"action": "BLOCKED", "reason": "..."}
- If screen is PARTIAL_SECURE: reason from HTML only; ignore any visual assumptions

Output: strict JSON only. No preamble, no markdown fences.

Schema:
{
  "action": "tap"|"type"|"scroll"|"back"|"home"|"wait"|"TASK_COMPLETE"|"BLOCKED",
  "element_id": <int|null>,
  "value": "<string|null>",
  "scroll_direction": "up"|"down"|"left"|"right"|null,
  "requires_approval": <bool>,
  "reasoning": "<one sentence>",
  "confidence": <0.0–1.0>
}

---

USER TURN (each step):

Goal: Order 2 Chicken Biryani from Behrouz Biryani under ₹800 on Swiggy
Step: 3  Screen class: NORMAL  Secure fields: none

Current screen (Swiggy · Behrouz Biryani):
<p id=0>Behrouz Biryani · 4.1★ · 35 min delivery</p>
<scroller id=1 direction=vertical>
  <button id=2>Chicken Dum Biryani Half · ₹229 · Add</button>
  <button id=3>Chicken Dum Biryani Full · ₹389 · Add</button>
  <button id=4>Mutton Dum Biryani Full · ₹449 · Add</button>
</scroller>
<button id=5 position=bottom>View Cart (0 items)</button>

Previous steps:
1. Tapped search box → typed "Behrouz"
2. Tapped "Behrouz Biryani" from results
```

#### Expected Response

```json
{
  "action": "tap",
  "element_id": 3,
  "value": null,
  "scroll_direction": null,
  "requires_approval": false,
  "reasoning": "Full Chicken Biryani at ₹389 fits the budget (2x = ₹778 < ₹800)",
  "confidence": 0.94
}
```

#### Files to Create
```
app/src/main/java/com/rupantar/agent/
└── reasoning/
    ├── LLMReasoningEngine.kt
    ├── ModelRouter.kt
    ├── ReasoningContext.kt
    ├── PromptBuilder.kt
    ├── ClaudeApiClient.kt
    ├── GeminiApiClient.kt
    ├── ResponseParser.kt
    └── AgentAction.kt
```

---

### Task 6: Action Executor with Guardrails

#### Description
Translates `AgentAction` into real Android UI interactions. The v2 critical addition is a **Guardrail Layer** that intercepts any action flagged `requires_approval=true` and pauses execution until the user explicitly confirms in the overlay.

#### Guardrail Trigger Rules

```kotlin
val HIGH_STAKES_PATTERNS = listOf(
    Regex("(?i)place order"),
    Regex("(?i)pay now"),
    Regex("(?i)confirm (order|payment)"),
    Regex("(?i)proceed to pay"),
    Regex("(?i)₹\\d+ (pay|checkout)"),
    Regex("(?i)complete payment")
)

fun isHighStakesAction(action: AgentAction, nodeText: String): Boolean {
    return action.requiresApproval ||
           HIGH_STAKES_PATTERNS.any { it.containsMatchIn(nodeText) }
}
```

#### Workflow

```
AgentAction received
     │
     ▼
GuardrailChecker.evaluate(action, nodeMap)
     │
     ├─── isHighStakesAction?
     │      └── YES → Pause execution
     │            OverlayManager.showApprovalDialog(action, nodeText, reasoning)
     │            ├── User approves → execute
     │            └── User cancels → abort step, ask LLM for alternative
     │
     └─── Not high-stakes → execute immediately
               │
               ▼
          ActionExecutor.performAction(action, nodeMap)
               ├─── tap    → node.performAction(ACTION_CLICK)
               ├─── type   → node.performAction(ACTION_SET_TEXT, bundle)
               ├─── scroll → node.performAction(ACTION_SCROLL_FORWARD/BACKWARD)
               ├─── back   → performGlobalAction(GLOBAL_ACTION_BACK)
               ├─── home   → performGlobalAction(GLOBAL_ACTION_HOME)
               └─── wait   → delay(1500ms)
               │
               ▼
          ActionResultVerifier.verify(expectedChange, timeout=2000ms)
               ├─── Screen changed → SUCCESS
               └─── No change → FAILED → ErrorRecoveryManager
```

#### Files to Create
```
app/src/main/java/com/rupantar/agent/
└── action/
    ├── ActionExecutor.kt
    ├── GuardrailChecker.kt
    ├── GestureDispatcher.kt
    ├── ActionResultVerifier.kt
    └── ExecutionResult.kt
```

---

### Task 7: Session Memory, State Machine & User Preferences *(updated v4)*

#### Description
Maintains full session state and feeds context to the LLM. v4 adds two things: (1) an explicit **State Machine** as a *tracking layer* alongside the LLM loop, and (2) a **User Preference Store** for personalization across sessions.

#### State Machine — As Tracking, Not Control

The reviewed spec proposed replacing the LLM loop with a state machine. This is wrong — state machines cannot handle the dynamic, unpredictable UI of Swiggy/Zomato. However, a state machine as a *side-channel tracker* provides genuine value: it makes the session's progress legible, enables better overlayUI labels, and helps the self-critique loop (Task 11) detect when the agent has regressed.

```kotlin
enum class OrderFlowState {
    IDLE,
    APP_OPENING,
    SEARCHING,
    BROWSING_RESTAURANTS,
    VIEWING_MENU,
    CUSTOMIZING,
    CART_REVIEW,
    ADDRESS_SELECTION,
    PAYMENT_PENDING,       // triggers FULL human handoff
    AWAITING_CONFIRMATION, // guardrail triggered
    COMPLETED,
    FAILED,
    BLOCKED_HUMAN_NEEDED
}

class OrderStateMachine {
    var currentState: OrderFlowState = OrderFlowState.IDLE
        private set

    // Infer state from screen HTML content — not LLM, just pattern matching
    fun inferState(screenHtml: String, activePackage: String): OrderFlowState {
        val html = screenHtml.lowercase()
        return when {
            html.contains("search for restaurants") -> OrderFlowState.SEARCHING
            html.contains("add to cart") || html.contains("₹") && html.contains("button") 
                -> OrderFlowState.VIEWING_MENU
            html.contains("view cart") && html.contains("item") -> OrderFlowState.CART_REVIEW
            html.contains("select delivery address") -> OrderFlowState.ADDRESS_SELECTION
            html.contains("pay now") || html.contains("place order") 
                -> OrderFlowState.PAYMENT_PENDING
            html.contains("order placed") || html.contains("order confirmed") 
                -> OrderFlowState.COMPLETED
            else -> currentState  // don't regress if unknown
        }
    }

    fun transition(newState: OrderFlowState) {
        if (isValidTransition(currentState, newState)) {
            currentState = newState
        }
    }
}
```

The state machine feeds into:
- **Overlay UI**: shows "Browsing Menu" instead of generic "Step 4"
- **Self-critique**: detects regression (e.g., state went from CART_REVIEW back to SEARCHING)
- **Observability**: state transitions logged as events in trace

#### User Preference Store

Persists user preferences for personalization across sessions. Addresses a real gap: a user who always orders from the same restaurant shouldn't have to wait for the agent to browse through 20 options every time.

```kotlin
data class UserPreferences(
    val favoriteRestaurants: List<String> = emptyList(),    // "Behrouz Biryani", "Domino's"
    val favoriteCuisines: List<String> = emptyList(),       // "biryani", "pizza"
    val preferredDeliveryAddress: String? = null,           // label: "Home", "Office"
    val savedBudgetLimits: Map<String, Int> = emptyMap(),   // "lunch" -> 300, "dinner" -> 500
    val lastOrderedItems: List<String> = emptyList(),       // for quick reorder
    val avoidedIngredients: List<String> = emptyList()      // dietary restrictions
)

class UserPreferenceStore(private val db: PreferenceDatabase) {
    suspend fun save(prefs: UserPreferences) = db.save(prefs.encrypt())
    suspend fun load(): UserPreferences = db.load()?.decrypt() ?: UserPreferences()
    
    // Auto-update after successful order
    suspend fun recordSuccessfulOrder(restaurant: String, items: List<String>) {
        val current = load()
        save(current.copy(
            favoriteRestaurants = (listOf(restaurant) + current.favoriteRestaurants).take(10),
            lastOrderedItems = (items + current.lastOrderedItems).take(20)
        ))
    }
}
```

**Preference injection into Planner prompt:**
```
User preferences (optional context):
- Favorite restaurants: Behrouz Biryani, McDonald's
- Preferred address: Home
- Last ordered: Chicken Dum Biryani Full, Garlic Naan

Use this context to make better decisions, but always respect the explicit current goal.
```

#### Loop Detection (unchanged from v3)

```kotlin
fun detectLoop(steps: List<SessionStep>): LoopType { ... }
```

#### Files to Create
```
app/src/main/java/com/rupantar/agent/
└── session/
    ├── SessionManager.kt
    ├── AgentSession.kt
    ├── SessionStep.kt
    ├── OrderStateMachine.kt         ← NEW v4
    ├── UserPreferenceStore.kt        ← NEW v4
    ├── UserPreferences.kt            ← NEW v4
    ├── LoopDetector.kt
    └── db/
        ├── SessionDatabase.kt
        ├── SessionDao.kt
        ├── PreferenceDatabase.kt     ← NEW v4
        └── SessionEntity.kt
```

#### Description
Maintains the full state of an agent session: goal, steps taken, current screen, action history, and error counts. Feeds context to the LLM and persists sessions for debugging.

#### Requirements
- Store `goal`, `List<SessionStep>`, `status`, `errorCount`, `agentMode`
- Pass last 8 steps to LLM (configurable); summarize older steps to control token usage
- Loop detection: same action + same screen 3 consecutive times → trigger recovery
- Persist to Room DB; max 50 steps per session before graceful handoff

#### Loop Detection

```kotlin
fun detectLoop(steps: List<SessionStep>): LoopType {
    if (steps.size < 3) return LoopType.NONE
    val last3 = steps.takeLast(3)
    val sameAction = last3.all { it.actionTaken.type == last3[0].actionTaken.type }
    val sameElement = last3.all { it.actionTaken.elementId == last3[0].actionTaken.elementId }
    val similarScreen = last3.all {
        levenshteinSimilarity(it.screenHtml, last3[0].screenHtml) > 0.85f
    }
    return when {
        sameAction && sameElement && similarScreen -> LoopType.HARD
        sameAction && similarScreen               -> LoopType.SOFT
        else                                      -> LoopType.NONE
    }
}
```

#### Files to Create
```
app/src/main/java/com/rupantar/agent/
└── session/
    ├── SessionManager.kt
    ├── AgentSession.kt
    ├── SessionStep.kt
    ├── LoopDetector.kt
    └── db/
        ├── SessionDatabase.kt
        ├── SessionDao.kt
        └── SessionEntity.kt
```

---

### Task 8: Overlay UI with Thought Transparency

#### Description
Persistent floating overlay using `SYSTEM_ALERT_WINDOW`. The v2 addition is **Thought Transparency**: every action the agent takes shows the one-sentence LLM reasoning, making the AI's decisions legible and building user trust.

#### UI States

```
─── Normal Active State ─────────────────────────────────────

┌──────────────────────────────────────────────────┐
│ 🤖 Agent Active                            [−]  │
├──────────────────────────────────────────────────┤
│ Goal: Order Biryani from Behrouz < ₹800          │
│ Step 4  ·  Swiggy  ·  🟢 Normal  ·  94% conf    │
├──────────────────────────────────────────────────┤
│ 💭 Why:                                          │
│  "Full Chicken Biryani ₹389 fits budget          │
│   (2x = ₹778, under ₹800 limit)"                │
├──────────────────────────────────────────────────┤
│ ⏳ Tapping: "Chicken Dum Biryani Full"           │
├──────────────────────────────────────────────────┤
│  [⏸ Pause]              [✋ Stop]               │
└──────────────────────────────────────────────────┘

─── Guardrail Approval State ────────────────────────────────

┌──────────────────────────────────────────────────┐
│ ⚠️  Approval Needed — Financial Action           │
├──────────────────────────────────────────────────┤
│ Agent wants to tap:                              │
│ "PLACE ORDER — ₹778"                            │
│                                                  │
│ 💭 "Cart has 2x Chicken Biryani at ₹778,        │
│     within the ₹800 budget"                     │
│                                                  │
│  [✅ Approve & Place Order]  [❌ Cancel]         │
└──────────────────────────────────────────────────┘

─── Secure Screen State ─────────────────────────────────────

┌──────────────────────────────────────────────────┐
│ 🔒 Secure Screen — Agent Paused                  │
├──────────────────────────────────────────────────┤
│ Payment screen is protected. Agent cannot        │
│ see or interact with payment fields.             │
│ Please complete payment manually.                │
│                                                  │
│  [▶ Resume After Payment]   [✋ Stop]            │
└──────────────────────────────────────────────────┘
```

#### Files to Create
```
app/src/main/java/com/rupantar/agent/
└── overlay/
    ├── OverlayManager.kt
    ├── OverlayWindowParams.kt
    └── ui/
        ├── AgentOverlayView.kt
        ├── ThoughtBubbleView.kt
        ├── GuardrailApprovalView.kt
        ├── SecureScreenNoticeView.kt
        └── OverlayViewModel.kt
```

---

### Task 9: Goal & Intent Manager

#### Description
Handles user input, parses natural language goals, and converts them into structured `AgentGoal` objects with optional constraints (budget, restaurant, item, quantity).

```kotlin
sealed class AgentGoal {
    data class FreeText(val text: String) : AgentGoal()
    data class OrderFood(
        val item: String, val restaurant: String?,
        val quantity: Int = 1, val maxBudget: Int?, val app: TargetApp
    ) : AgentGoal()
    data class TrackOrder(val app: TargetApp) : AgentGoal()
    data class ReorderLast(val app: TargetApp) : AgentGoal()
}
```

#### Files to Create
```
app/src/main/java/com/rupantar/agent/
└── goal/
    ├── GoalParser.kt
    ├── AgentGoal.kt
    ├── GoalTemplates.kt
    └── GoalValidator.kt
```

---

### Task 10: App Launcher & Multi-App Module Architecture *(updated v4)*

#### Description
Opens target apps and manages cold/warm launch. v4 adds a **proper multi-app module structure** so that app-specific knowledge (selectors, flows, known UI patterns) is cleanly separated and new apps can be added without touching core logic.

#### Multi-App Module Structure

Each supported app gets its own module under `:automation` with three components:

```
:automation
├── base/          ← shared interfaces all app modules implement
├── zomato/        ← Zomato-specific selectors, flows, interruptions
├── swiggy/        ← Swiggy-specific selectors, flows, interruptions
└── blinkit/       ← future: Blinkit quick commerce (same pattern)
```

Each app module defines:

```kotlin
// base/AppAutomationModule.kt
interface AppAutomationModule {
    val packageName: String
    val appName: String
    
    // Known screen signatures for state machine inference
    val screenSignatures: Map<OrderFlowState, List<String>>
    
    // Known safe popup dismiss patterns
    val dismissablePopups: Map<Regex, String>   // pattern → button text to tap
    
    // High-stakes action keywords specific to this app
    val guardrailKeywords: List<String>
    
    // Deep links for faster navigation (optional)
    fun buildSearchDeepLink(query: String): String?
}

// swiggy/SwiggyModule.kt
object SwiggyModule : AppAutomationModule {
    override val packageName = "in.swiggy.android"
    override val appName = "Swiggy"
    
    override val screenSignatures = mapOf(
        OrderFlowState.SEARCHING to listOf("search for restaurants", "what are you craving"),
        OrderFlowState.VIEWING_MENU to listOf("add to cart", "customise"),
        OrderFlowState.CART_REVIEW to listOf("view cart", "go to cart"),
        OrderFlowState.PAYMENT_PENDING to listOf("place order", "pay using")
    )
    
    override val dismissablePopups = mapOf(
        Regex("(?i)rate (your )?last order") to "Later",
        Regex("(?i)notifications? (for|from) swiggy") to "Not now",
        Regex("(?i)(new )?offer available") to "Skip",
        Regex("(?i)turn on location") to "Allow once"
    )
    
    override val guardrailKeywords = listOf(
        "Place Order", "Pay using", "Proceed to Pay", "Confirm Order"
    )
    
    override fun buildSearchDeepLink(query: String) =
        "swiggy://search?q=${Uri.encode(query)}"
}
```

The `AgentOrchestrator` loads the correct module at session start:

```kotlin
val module = AppModuleRegistry.get(goal.targetApp)
// module.screenSignatures → feeds OrderStateMachine
// module.dismissablePopups → feeds InterruptionDetector
// module.guardrailKeywords → feeds GuardrailChecker
```

This means adding Zomato support is just creating `ZomatoModule.kt` — no changes to core agent logic.

#### App Launch Logic (unchanged)

```kotlin
fun launch(target: TargetApp, context: Context) {
    val isInstalled = isAppInstalled(target.packageName, context)
    if (!isInstalled) { notifyUser("${target.name} is not installed"); return }
    if (isInForeground(target.packageName)) return
    val intent = context.packageManager.getLaunchIntentForPackage(target.packageName)
    context.startActivity(intent?.apply { addFlags(Intent.FLAG_ACTIVITY_NEW_TASK) })
}
```

#### Files to Create
```
app/src/main/java/com/rupantar/agent/
└── automation/
    ├── base/
    │   ├── AppAutomationModule.kt    ← NEW v4
    │   └── AppModuleRegistry.kt     ← NEW v4
    ├── swiggy/
    │   └── SwiggyModule.kt          ← NEW v4
    ├── zomato/
    │   └── ZomatoModule.kt          ← NEW v4
    └── navigation/
        ├── AppLauncher.kt
        ├── AppStateDetector.kt
        └── DeepLinkBuilder.kt
```

#### Description
Opens Swiggy/Zomato, handles cold/warm launch, detects foreground state, and manages deep-link launching where supported.

```kotlin
fun launch(target: TargetApp, context: Context) {
    val isInstalled = isAppInstalled(target.packageName, context)
    if (!isInstalled) { notifyUser("${target.name} is not installed"); return }
    
    if (isInForeground(target.packageName)) return // already active
    
    val intent = context.packageManager.getLaunchIntentForPackage(target.packageName)
    context.startActivity(intent?.apply { addFlags(Intent.FLAG_ACTIVITY_NEW_TASK) })
}
```

#### Files to Create
```
app/src/main/java/com/rupantar/agent/
└── navigation/
    ├── AppLauncher.kt
    ├── AppStateDetector.kt
    └── DeepLinkBuilder.kt
```

---

### Task 11: Error Recovery, Retry & Self-Critique *(updated v4)*

#### Description
Multi-level recovery from failed actions. v4 adds a **Self-Critique Loop** triggered every 3 steps — an independent LLM call that reviews progress and can rewrite the plan if the agent is stuck or going in the wrong direction. This is validated by DroidAgent research which showed self-critique reduces stuck-loop failures by ~25%.

#### Self-Critique Loop

Every 3 steps, a separate critique call is made to Claude Sonnet (not the fast model — critique requires reasoning quality):

```kotlin
class SelfCritiqueEngine {
    
    suspend fun critique(
        goal: String,
        plan: AgentPlan,
        recentSteps: List<SessionStep>,
        currentState: OrderFlowState
    ): CritiqueResult {
        
        val prompt = """
            You are reviewing an AI agent's progress on a food ordering task.
            
            Goal: $goal
            Current plan step: ${plan.currentStep} of ${plan.totalSteps}
            Expected state: ${plan.expectedStateAtStep(plan.currentStepIndex)}
            Actual state: $currentState
            
            Last 3 actions taken:
            ${recentSteps.takeLast(3).joinToString("\n") { 
                "- ${it.actionTaken.type} on '${it.actionTaken.reasoning}' → ${it.executionResult}" 
            }}
            
            Assessment questions:
            1. Is the agent making progress toward the goal?
            2. Is the current state appropriate for this stage of the plan?
            3. Should the plan be revised?
            
            Return JSON:
            {
              "on_track": true/false,
              "issue": "description or null",
              "recommended_action": "continue" | "revise_plan" | "go_back" | "human_handoff",
              "revised_plan_step": "new instruction or null"
            }
        """.trimIndent()
        
        return claudeClient.call(prompt, maxTokens = 200)
            .let { parseCritiqueResponse(it) }
    }
}

data class CritiqueResult(
    val onTrack: Boolean,
    val issue: String?,
    val recommendedAction: CritiqueAction,
    val revisedPlanStep: String?
)

enum class CritiqueAction { CONTINUE, REVISE_PLAN, GO_BACK, HUMAN_HANDOFF }
```

**Critique integration in AgentOrchestrator:**

```kotlin
if (sessionManager.stepCount % 3 == 0 && sessionManager.stepCount > 0) {
    val critique = selfCritiqueEngine.critique(goal, plan, recentSteps, stateMachine.currentState)
    when (critique.recommendedAction) {
        CONTINUE        -> { /* continue normally */ }
        REVISE_PLAN     -> plan.updateCurrentStep(critique.revisedPlanStep!!)
        GO_BACK         -> actionExecutor.execute(AgentAction(type = ActionType.BACK))
        HUMAN_HANDOFF   -> pauseForHuman(critique.issue ?: "Agent review needed")
    }
}
```

#### Recovery Decision Tree (unchanged from v3, with secure screen awareness)

```
Action fails
     │
     ▼
SecureScreenClass in [FULL_BLACKOUT, SERVICE_REVOKED]? → Immediate human handoff
     │
     ▼
RetryCount < 3? → retry (+500ms delay each)
     │
     ▼
Re-capture + ask LLM for alternative
     │
     ├── Alternative succeeds → reset counter
     └── RecoveryAttempts ≥ 5 → SESSION_FAILED → Human handoff
```

#### Known Popup Handlers (now loaded from AppAutomationModule)

```kotlin
// Loaded from SwiggyModule.dismissablePopups / ZomatoModule.dismissablePopups
// No hardcoded patterns in core logic
val dismissablePopups = currentAppModule.dismissablePopups
```

#### Files to Create
```
app/src/main/java/com/rupantar/agent/
└── recovery/
    ├── ErrorRecoveryManager.kt
    ├── SelfCritiqueEngine.kt        ← NEW v4
    ├── CritiqueResult.kt            ← NEW v4
    ├── RetryPolicy.kt
    ├── InterruptionDetector.kt      (now uses AppAutomationModule popups)
    └── RecoveryStrategy.kt
```

#### Description
Multi-level recovery from failed actions including loop-breaking, popup dismissal, and graceful human handoff. Enhanced in v2 with secure screen awareness — certain classifications skip retries entirely.

#### Recovery Decision Tree

```
Action fails
     │
     ▼
SecureScreenClass in [FULL_BLACKOUT, SERVICE_REVOKED]?
     └── YES → Immediate human handoff (no retry possible)
     │
     ▼
RetryCount < 3?
     ├── YES → Retry same action (+500ms delay each)
     └── NO  → Re-capture screen, ask LLM for alternative approach
               │
               ├── Alternative succeeds → reset counter
               └── Fails → RecoveryAttempts++
                    ├── < 5 → go back, scroll up, try again
                    └── ≥ 5 → SESSION_FAILED → Human handoff
```

#### Known Popup Handlers

```kotlin
val KNOWN_INTERRUPTIONS = mapOf(
    Regex("(?i)rate (your|this) (order|experience)") to DismissAction("Later"),
    Regex("(?i)allow notifications")                 to DismissAction("Not now"),
    Regex("(?i)update available")                    to DismissAction("Skip"),
    Regex("(?i)location access")                     to AllowAction("Allow once"),
    Regex("(?i)enter otp|verify (your )?number")     to BlockedAction("OTP required"),
    Regex("(?i)captcha")                             to BlockedAction("CAPTCHA detected")
)
```

#### Files to Create
```
app/src/main/java/com/rupantar/agent/
└── recovery/
    ├── ErrorRecoveryManager.kt
    ├── RetryPolicy.kt
    ├── InterruptionDetector.kt
    └── RecoveryStrategy.kt
```

---

### Task 12: Sensitive Data Redaction Layer (NEW)

#### Description
A mandatory security layer that runs **before any data leaves the device**. Ensures zero credentials, PII, or payment data are transmitted to the LLM API. Required for DPDP Act (India, 2023) compliance.

#### Why This Is Critical
The accessibility tree of Swiggy/Zomato may contain: saved address details, last 4 digits of saved cards, UPI IDs, phone numbers, and OTP fields. Sending these to a cloud API creates privacy liability.

#### Redaction Rules

```kotlin
val SENSITIVE_RESOURCE_ID_PATTERNS = listOf(
    Regex("(?i)password|passwd"),
    Regex("(?i)otp|one.?time"),
    Regex("(?i)cvv|cvc|card.?number"),
    Regex("(?i)upi.?pin|mpin"),
    Regex("(?i)account.?number"),
    Regex("(?i)pan.?number")
)

val SENSITIVE_TEXT_PATTERNS = listOf(
    Regex("\\d{10}"),                                 // phone numbers
    Regex("\\d{4}\\s\\d{4}\\s\\d{4}\\s\\d{4}"),     // card numbers
    Regex("[A-Z]{5}\\d{4}[A-Z]"),                    // PAN numbers
    Regex("\\b\\d{6}\\b")                            // 6-digit OTPs
)

fun redactHtml(html: String, nodeMap: Map<Int, AccessibilityNodeInfo>): String {
    var redacted = html
    // Resource ID-based redaction
    nodeMap.forEach { (id, node) ->
        val resId = node.viewIdResourceName ?: ""
        if (SENSITIVE_RESOURCE_ID_PATTERNS.any { it.containsMatchIn(resId) }) {
            redacted = redacted.replace(Regex("id=$id[^>]*>[^<]+"), "id=$id>[REDACTED]")
        }
    }
    // Text pattern-based redaction
    SENSITIVE_TEXT_PATTERNS.forEach { pattern ->
        redacted = redacted.replace(pattern, "[REDACTED]")
    }
    return redacted
}
```

#### Redaction in Pipeline

```
UITreeParser.parse() → ParsedScreen
     │
     ▼
SensitiveDataRedactor.redact(parsedScreen.htmlRepresentation, nodeMap)
     │
     ▼
RedactedScreen {
    redactedHtml: String,                  // safe for API — no PII
    nodeMap: Map<Int, AccessibilityNodeInfo>  // original preserved for action execution
}
     │
     ▼
PromptBuilder.build(redactedScreen, ...) → API Call
```

**Important:** `nodeMap` is never transmitted — it stays on-device for action execution only. Redaction applies to the string going to the API, not to the action capability.

#### Files to Create
```
app/src/main/java/com/rupantar/agent/
└── security/
    ├── SensitiveDataRedactor.kt
    ├── RedactionRule.kt
    └── RedactedScreen.kt
```

---

### Task 13: Platform Compliance Manager (NEW)

#### Description
Startup and runtime compliance checks that determine which `AgentMode` the app should operate in, based on current Android version and active platform restrictions.

#### Compliance Checks

```kotlin
data class ComplianceReport(
    val androidVersion: Int,
    val isAdvancedProtectionActive: Boolean,     // Android 16+
    val isSideloadedWithRestriction: Boolean,    // Android 13+ non-session install
    val accessibilityServiceGranted: Boolean,
    val overlayPermissionGranted: Boolean,
    val mediaProjectionAvailable: Boolean,
    val recommendedMode: AgentMode
)

enum class AgentMode {
    FULL_AUTO,       // All permissions OK, no restrictions
    SUPERVISED_ONLY, // Advanced Protection active → force per-step approval
    DEGRADED,        // Service revoked → guide user to re-enable
    UNAVAILABLE      // Cannot operate at all
}
```

#### Startup Flow

```
App.onCreate()
     │
     ▼
ComplianceManager.runChecks()
     │
     ├─── Android < 26? → "Android 8.0 minimum required" → block
     │
     ├─── Accessibility Service not granted?
     │      → Show onboarding: guide to Settings > Accessibility
     │
     ├─── Sideload restriction (Android 13+, non-session install)?
     │      → Show: "If accessibility permission is grayed out,
     │               install via ADB or a package manager app (SAI)"
     │
     ├─── Advanced Protection Mode active (Android 16+)?
     │      → Show: "Advanced Protection Mode is blocking screen access.
     │               Agent will run in Supervised Mode — you approve each step."
     │         Force AgentMode.SUPERVISED_ONLY
     │
     └─── All OK → AgentMode.FULL_AUTO
```

#### Runtime Revocation Monitoring

```kotlin
// Monitors for runtime permission revocation (APM enabling mid-session)
class PermissionRevocationReceiver : BroadcastReceiver() {
    override fun onReceive(context: Context, intent: Intent) {
        if (intent.action == "android.permission.REVOKE_RUNTIME_PERMISSIONS") {
            AgentOrchestrator.pause(reason = "Accessibility permission revoked by system")
            OverlayManager.showPermissionRevokedAlert()
        }
    }
}
```

#### Files to Create
```
app/src/main/java/com/rupantar/agent/
└── compliance/
    ├── ComplianceManager.kt
    ├── ComplianceReport.kt
    ├── AgentMode.kt
    └── PermissionRevocationReceiver.kt
```

---

### Task 14: Screen Diff & Deduplication Engine *(NEW v3)*

#### Description
A lightweight engine that compares successive screen states and decides whether a new LLM call is warranted. Skips the entire Reasoning Phase if the screen hasn't changed meaningfully — such as during animation frames, loading spinners, or minor UI redraws. This is one of the highest-ROI optimizations available: tests on food delivery apps show 25–35% of captured screen events are duplicates or near-duplicates of the previous state.

#### Why This Was Missing in v1/v2
The original plan triggered a full LLM reasoning cycle on every `TYPE_WINDOW_CONTENT_CHANGED` event. These events fire constantly — on every RecyclerView scroll frame, every animation tick, every blinking cursor. Without deduplication, the agent wastes API budget on screens it's already reasoned about.

#### Core Approach: Structural Hash + Similarity Score

Two-stage check:
1. **Fast hash check** (< 1ms): SHA-256 of the pruned HTML string. If identical hash → skip immediately.
2. **Similarity check** (< 10ms): Levenshtein ratio on pruned HTML. If similarity > 90% → skip. Between 70–90% → pass through but flag as "minor update" so LLM knows to focus on what changed.

```kotlin
data class ScreenDiffResult(
    val shouldSkipLLM: Boolean,
    val changeType: ScreenChangeType,
    val changedNodeIds: List<Int>,      // which elements changed
    val similarityScore: Float          // 0.0 = completely different, 1.0 = identical
)

enum class ScreenChangeType {
    IDENTICAL,          // hash match → skip
    TRIVIAL,            // 90–99% similar → skip (loading indicator, timestamp)
    MINOR,              // 70–90% similar → pass through with diff hint to LLM
    SIGNIFICANT,        // < 70% similar → full LLM reasoning cycle
    NEW_SCREEN          // screen title changed → always full reasoning
}
```

#### Workflow

```
AccessibilityEvent received → UITreeParser.parse() → SemanticPruner.prune()
     │
     ▼
ScreenDiffEngine.compare(previousScreen, currentScreen)
     │
     ├─── IDENTICAL  → Drop event. No action.
     │
     ├─── TRIVIAL    → Drop event. Update previousScreen reference.
     │
     ├─── MINOR      → Pass to Reasoning with:
     │                 "MINOR UPDATE: elements [id=3, id=7] changed since last step.
     │                  Focus reasoning on these changes."
     │                 → Use FAST model tier (not Sonnet)
     │
     ├─── SIGNIFICANT → Full reasoning cycle, model router decides tier
     │
     └─── NEW_SCREEN  → Full reasoning cycle, always Sonnet (new context needed)
```

#### Diff Hint Injection

When change type is MINOR, the ScreenDiffEngine injects a structured diff hint into the prompt:

```
[SCREEN DIFF — MINOR UPDATE]
Changed since last step:
- id=3 "View Cart (0 items)" → "View Cart (2 items)"   [text change]
- id=7 "Add" → "Added ✓"                               [state change]
Unchanged: all other elements

Only reason about the changed elements above unless goal requires broader context.
```

This reduces reasoning tokens by ~40% on MINOR change steps because the LLM doesn't need to re-read the full HTML.

#### Performance Targets

| Metric | Target |
|--------|--------|
| Hash check latency | < 1ms |
| Similarity check latency | < 15ms |
| Steps skipped (IDENTICAL + TRIVIAL) | 25–35% of all events |
| Token savings from MINOR diff hints | ~40% reduction on affected steps |

#### Files to Create
```
app/src/main/java/com/rupantar/agent/
└── perception/
    ├── ScreenDiffEngine.kt
    ├── ScreenDiffResult.kt
    ├── ScreenChangeType.kt
    └── DiffHintBuilder.kt
```

#### Claude Code Command
```bash
claude "Implement ScreenDiffEngine.kt that:
  1. Computes SHA-256 hash of pruned HTML; returns IDENTICAL if matched.
  2. Computes Levenshtein similarity ratio; classifies TRIVIAL/MINOR/SIGNIFICANT/NEW_SCREEN.
  3. On MINOR: identifies changed node IDs by diffing nodeMap text content.
  4. Returns ScreenDiffResult with changeType, changedNodeIds, similarityScore.
  Also implement DiffHintBuilder.kt that formats the diff as a structured prompt injection."
```

---

### Task 15: On-Device LLM Layer — MediaPipe & llama.cpp *(updated v4)*

#### Description
A local, fully offline LLM for popup classification, routing pre-classification, and offline fallback. v4 now documents **both runtimes** — MediaPipe/Gemma and llama.cpp — with a clear trade-off guide so the team can choose the right one.

#### Runtime Comparison

| Aspect | MediaPipe / Google AI Edge | llama.cpp |
|--------|---------------------------|-----------|
| Android integration | Native Java/Kotlin API, no JNI | Requires JNI wrapper or NDK |
| Supported models | Gemma family, Phi-2, LoRA-tuned | Any GGUF model (Llama, Mistral, Phi, Qwen, etc.) |
| Model format | `.task` (MediaPipe specific) | `.gguf` (universal) |
| GPU acceleration | Automatic via Android GPU | Manual backend config (OpenCL, Vulkan) |
| Min device requirement | High-end (Pixel 8 / S23+) | Any device (CPU fallback always works) |
| Inference speed (1B model) | 15–30 tok/sec (GPU) | 5–15 tok/sec (CPU), 20–35 tok/sec (GPU) |
| Model ecosystem | Google-curated | Entire HuggingFace GGUF ecosystem |
| Update cadence | Google controls | Community-driven, faster iteration |
| Play Store concerns | None | None (runs locally) |
| **Recommended for** | Production (Pixel/Samsung users) | Dev/research, wider device support |

**Decision for this project:** Use **MediaPipe as primary** (better Android integration, automatic GPU, Gemma 3 1B is well-optimized). Use **llama.cpp as fallback** for devices where MediaPipe fails or for developers who need GGUF flexibility.

#### MediaPipe Setup (Primary)

```kotlin
// build.gradle.kts
implementation("com.google.mediapipe:tasks-genai:0.10.27")

// Note: MediaPipe LLM Inference API is migrating to LiteRT-LM
// Check https://ai.google.dev/edge for latest — use tasks-genai until LiteRT-LM stabilizes

val options = LlmInference.LlmInferenceOptions.builder()
    .setModelPath(localModelPath)          // Gemma 3 1B q4 .task file
    .setMaxTokens(512)
    .setPreferredBackend(LlmInference.Backend.GPU)
    .build()
    
val onDeviceModel = LlmInference.createFromOptions(context, options)
```

#### llama.cpp Setup (Fallback / Alternative)

```kotlin
// Use the gguf-kotlin or llama-android JNI wrapper
// Recommended: llama.android (https://github.com/shubham0204/llama.android)
// Model: Llama 3.2 1B Instruct Q4_K_M (~800MB)

implementation("io.github.shubham0204:llama-android:0.1.0")

val llamaParams = LlamaParams(
    modelPath = localModelPath,           // .gguf file
    nCtx = 2048,
    nThreads = 4,
    nGpuLayers = 20                       // set to 0 for CPU-only
)
val llamaModel = LlamaAndroid.create(llamaParams)
```

#### Runtime Selection Logic

```kotlin
class OnDeviceModelManager(context: Context) {
    
    private val runtime: OnDeviceRuntime = selectRuntime(context)
    
    private fun selectRuntime(context: Context): OnDeviceRuntime {
        val availableRam = getAvailableRamMB(context)
        if (availableRam < 2000) return OnDeviceRuntime.DISABLED
        
        return try {
            // Try MediaPipe first (better Android integration)
            MediaPipeRuntime(context).also { it.validate() }
        } catch (e: Exception) {
            // Fall back to llama.cpp
            LlamaCppRuntime(context)
        }
    }
}

enum class OnDeviceRuntime { MEDIAPIPE, LLAMA_CPP, DISABLED }
```

#### Three On-Device Use Cases (unchanged from v3)

1. **Popup Classifier** — dismiss common interruptions in < 50ms, zero API cost
2. **Step Complexity Pre-Classifier** — SIMPLE vs COMPLEX hint for ModelRouter
3. **Offline Full Reasoner** — functional fallback when no network

#### Files to Create
```
app/src/main/java/com/rupantar/agent/
└── ondevice/
    ├── OnDeviceModelManager.kt       (runtime selection logic)
    ├── MediaPipeRuntime.kt           ← updated v4
    ├── LlamaCppRuntime.kt            ← NEW v4
    ├── OnDeviceRuntime.kt            ← NEW v4 (enum + interface)
    ├── OnDevicePopupClassifier.kt
    ├── OnDeviceComplexityClassifier.kt
    ├── OnDeviceFullReasoner.kt
    ├── ModelDownloadManager.kt
    └── OfflineModeCoordinator.kt
```

#### Description
A local, fully offline LLM running on-device via **Google AI Edge (MediaPipe LLM Inference API)**. Uses a quantized Gemma 3 1B model (q4, ~1.2GB, ~15–30 tok/sec on mid-range Android). This is **not** a replacement for cloud LLMs — it handles three specific lightweight tasks that don't require Sonnet-level reasoning, eliminating API calls for those use cases entirely.

#### Why Add This in v3?

Three production problems this solves:

1. **Popup detection without API cost**: Every "Rate your order" or "Enable notifications" popup currently triggers a full cloud LLM call (cost: ~₹0.10–0.40 each, latency: 1–3s). An on-device model can classify and dismiss these in < 50ms, zero cost, zero network.

2. **Routing pre-classification**: Before sending to the cloud ModelRouter, an on-device model can pre-classify step complexity (SIMPLE/COMPLEX) in < 100ms. This reduces misrouting errors where a SIMPLE step accidentally gets sent to Sonnet.

3. **Offline/privacy mode**: Users on slow connections or with strict privacy requirements can run the agent in a degraded but functional mode using only the on-device model for all decisions. Accuracy drops (~40–50% task completion vs ~70% with cloud) but remains usable for simple navigation.

#### Hardware Requirements

| Device Tier | RAM | Expected Performance |
|-------------|-----|---------------------|
| Flagship (Pixel 8, Galaxy S24+) | 8–12GB | 25–35 tok/sec, < 100ms first token |
| Mid-range (Pixel 6a, Moto Edge) | 6–8GB | 12–20 tok/sec, 150–200ms first token |
| Budget (< 6GB RAM) | < 6GB | Not supported — on-device layer disabled |

The app checks available RAM on startup and disables on-device inference below 6GB free RAM.

#### Three On-Device Use Cases

**1. Popup Classifier**
```kotlin
object OnDevicePopupClassifier {
    // Input: current screen HTML (< 200 tokens)
    // Output: PopupAction in < 50ms
    
    suspend fun classify(screenHtml: String): PopupAction {
        val prompt = """
            Screen content:
            $screenHtml
            
            Is there a dismissable popup/dialog unrelated to the user's food order?
            If yes, what button text dismisses it?
            Reply in JSON: {"has_popup": bool, "dismiss_text": "string or null"}
        """.trimIndent()
        
        return onDeviceModel.generate(prompt, maxTokens = 50)
            .let { parsePopupResponse(it) }
    }
}
```

**2. Step Complexity Pre-Classifier**
```kotlin
object OnDeviceComplexityClassifier {
    // Runs BEFORE the cloud ModelRouter to validate routing decision
    // Catches cases where a screen looks simple but requires budget comparison
    
    suspend fun classify(screenHtml: String, goal: String): StepComplexity {
        val prompt = """
            Goal: $goal
            Screen: $screenHtml
            Is this step SIMPLE (obvious single tap/scroll) or COMPLEX (comparison/budget needed)?
            Reply: SIMPLE or COMPLEX
        """.trimIndent()
        
        return when (onDeviceModel.generate(prompt, maxTokens = 5).trim()) {
            "COMPLEX" -> StepComplexity.COMPLEX
            else -> StepComplexity.SIMPLE
        }
    }
}
```

**3. Offline Mode Fallback**
Full step reasoning on-device when network is unavailable. Accuracy is lower but maintains session continuity for simple navigation tasks.

#### Integration Architecture

```
ScreenDiffEngine → SIGNIFICANT change detected
     │
     ▼
OnDeviceLayer.preProcess(parsedScreen)
     │
     ├── Popup detected? → dismiss via ActionExecutor → skip cloud call entirely
     │
     ├── Complexity pre-classify → feed into ModelRouter as hint
     │
     └── NetworkAvailable check:
          ├── YES → normal cloud reasoning cycle
          └── NO  → OnDeviceFullReasoner → AgentAction (offline mode)
```

#### Setup: Google AI Edge / MediaPipe

```kotlin
// build.gradle.kts
implementation("com.google.mediapipe:tasks-genai:0.10.24")

// Model download (one-time, ~1.2GB)
// Gemma 3 1B IT q4 — optimized for Android inference
val modelUrl = "https://huggingface.co/google/gemma-3-1b-it-q4/resolve/main/gemma3-1b-it-q4.task"

// LLM Inference setup
val options = LlmInference.LlmInferenceOptions.builder()
    .setModelPath(localModelPath)
    .setMaxTokens(512)
    .setPreferredBackend(LlmInference.Backend.GPU)   // fallback to CPU
    .build()
    
val onDeviceModel = LlmInference.createFromOptions(context, options)
```

#### Offline Mode User Communication

When the agent switches to offline mode mid-session, the overlay shows:
```
┌─────────────────────────────────────────────────────┐
│ 📵 Offline Mode — Reduced Accuracy                  │
├─────────────────────────────────────────────────────┤
│ No network. Using on-device AI (Gemma 3 1B).        │
│ Simple navigation works. Complex decisions may       │
│ require your guidance.                              │
│                                                     │
│ [Continue Offline]   [Wait for Connection]          │
└─────────────────────────────────────────────────────┘
```

#### Files to Create
```
app/src/main/java/com/rupantar/agent/
└── ondevice/
    ├── OnDeviceModelManager.kt
    ├── OnDevicePopupClassifier.kt
    ├── OnDeviceComplexityClassifier.kt
    ├── OnDeviceFullReasoner.kt
    ├── ModelDownloadManager.kt
    └── OfflineModeCoordinator.kt
```

#### Claude Code Command
```bash
claude "Implement OnDeviceModelManager.kt using Google AI Edge MediaPipe LLM Inference API
        with Gemma 3 1B q4. Include:
        - RAM check on init (disable if < 6GB available)
        - Async model loading with progress callback
        - OnDevicePopupClassifier: classify popup + dismiss text from HTML < 200 tokens
        - OnDeviceComplexityClassifier: SIMPLE vs COMPLEX classification in < 5 output tokens
        - Graceful fallback if model fails to load or GPU unavailable"
```

---

### Task 16: Agent Observability & Tracing *(NEW v3)*

#### Description
A production-grade observability layer that records every step of every agent session as a structured trace — capturing screen state, model used, tokens consumed, latency, confidence, guardrail events, and action outcomes. Enables debugging of failures, prompt regression testing, and cost attribution. Follows **OpenTelemetry (OTEL) conventions** as the 2026 industry standard for LLM tracing.

#### Why This Was Missing in v1/v2

Without observability, you are flying blind in production. When a user reports "the agent ordered the wrong item," you have no way to replay the session, see what HTML was sent to the LLM, what it reasoned, why it chose that element, or whether the guardrail should have fired. Real production agentic systems require this from day one.

#### What Gets Traced

Every `SessionStep` generates a **Span** with:

```
SESSION TRACE
├── session_id: "uuid"
├── goal: "Order 2 Chicken Biryani from Behrouz under ₹800"
├── target_app: "swiggy"
├── total_duration_ms: 47,230
├── total_cost_inr: 2.85
├── outcome: COMPLETED | FAILED | BLOCKED | ABANDONED
│
├── STEP 1 SPAN
│   ├── step_number: 1
│   ├── screen_class: NORMAL
│   ├── raw_node_count: 847
│   ├── pruned_node_count: 62
│   ├── token_estimate_input: 830
│   ├── model_used: GEMINI_FLASH
│   ├── llm_latency_ms: 640
│   ├── action_type: TAP
│   ├── element_id: 3
│   ├── element_text: "Search for restaurants"
│   ├── reasoning: "Need to search for Behrouz Biryani"
│   ├── confidence: 0.93
│   ├── guardrail_triggered: false
│   ├── execution_success: true
│   └── screen_diff_type: SIGNIFICANT
│
├── STEP 2 SPAN
│   ├── model_used: GEMINI_FLASH
│   ├── screen_diff_type: TRIVIAL        ← LLM call skipped
│   └── skipped_reason: "screen_diff_trivial"
│
└── STEP 4 SPAN
    ├── model_used: CLAUDE_SONNET
    ├── guardrail_triggered: true
    ├── guardrail_reason: "Place Order button — financial action"
    ├── human_approved: true
    └── execution_success: true
```

#### Architecture

```
AgentOrchestrator emits StepCompleted event
     │
     ▼
ObservabilityTracer.recordStep(sessionStep)
     │
     ├── Build OTEL Span with all metadata
     ├── Write to local TraceBuffer (Ring buffer, 100 steps max)
     ├── Persist to Room DB (TraceEntity)
     └── If network available + exportEnabled:
          └── Export to Langfuse self-hosted / custom OTEL endpoint
```

#### Self-Hosted Langfuse Integration

Langfuse is open-source (MIT licensed) and can be self-hosted within Rupantar Technologies' infrastructure — keeping all trace data on-premises, satisfying DPDP Act data residency requirements.

```kotlin
class LangfuseTraceExporter(
    private val endpoint: String,   // "https://your-langfuse.rupantar.in"
    private val publicKey: String,
    private val secretKey: String
) {
    suspend fun exportSession(session: AgentSession) {
        val trace = LangfuseTrace(
            id = session.id,
            name = "food_order_agent",
            input = session.goal,
            output = session.finalStatus.name,
            metadata = mapOf(
                "app" to session.targetApp,
                "total_cost_inr" to session.totalCostInr,
                "model_distribution" to session.modelUsageStats
            )
        )
        val spans = session.steps.map { step ->
            LangfuseSpan(
                traceId = session.id,
                name = "step_${step.stepNumber}",
                input = step.screenHtml.take(500),      // truncated for storage
                output = step.actionTaken.toJson(),
                model = step.modelUsed.name,
                usage = TokenUsage(step.inputTokens, step.outputTokens),
                metadata = mapOf(
                    "confidence" to step.confidence,
                    "guardrail_triggered" to step.guardrailTriggered,
                    "screen_diff_type" to step.screenDiffType.name,
                    "execution_success" to step.executionResult.success
                )
            )
        }
        apiClient.ingestBatch(trace, spans)
    }
}
```

#### In-App Debug Dashboard

For development/internal builds, a swipeable debug panel in the overlay shows live trace data:

```
┌──────────────────────────────────────────────────┐
│ 📊 Session Trace — Debug View              [×]  │
├──────────────────────────────────────────────────┤
│ Steps: 6  |  Cost: ₹1.20  |  Skipped: 2         │
│ Models: Flash×4, Sonnet×2                        │
├──────────────────────────────────────────────────┤
│ Step 1: FLASH · 640ms · 830 tok · ✅ tap id=3   │
│ Step 2: SKIPPED (trivial diff)                   │
│ Step 3: FLASH · 520ms · 710 tok · ✅ type       │
│ Step 4: SONNET · 2,100ms · 980 tok · 🛡 guardrail│
│ Step 5: FLASH · 480ms · 690 tok · ✅ tap id=8   │
│ Step 6: SONNET · 1,800ms · 1,020 tok · ✅ tap   │
├──────────────────────────────────────────────────┤
│ [Export JSON]  [Copy Session ID]  [View in Langfuse]│
└──────────────────────────────────────────────────┘
```

#### Key Metrics to Track in Production

| Metric | Alert Threshold | Why It Matters |
|--------|----------------|----------------|
| Task completion rate | < 60% → alert | Primary success signal |
| Avg steps per task | > 20 → alert | Suggests loop or navigation failure |
| Guardrail trigger rate | > 30% → investigate | May indicate LLM over-aggression |
| FAST model usage | < 50% → investigate | Routing not working as expected |
| Steps skipped (diff) | < 15% → investigate | Dedup not firing — event tuning needed |
| Avg input tokens/step | > 1,800 → alert | Pruning regression |
| API error rate | > 5% → alert | Provider issue |
| Cost per session | > ₹8 → alert | Budget guard |

#### Files to Create
```
app/src/main/java/com/rupantar/agent/
└── observability/
    ├── ObservabilityTracer.kt
    ├── TraceExporter.kt               (OTEL-compatible)
    ├── LangfuseTraceExporter.kt       (self-hosted Langfuse)
    ├── TraceBuffer.kt                 (ring buffer, local)
    ├── SessionMetricsCalculator.kt
    ├── DebugPanelViewModel.kt
    └── db/
        ├── TraceDatabase.kt
        └── TraceDao.kt
```

#### Claude Code Command
```bash
claude "Implement ObservabilityTracer.kt that:
  1. Records every SessionStep as an OTEL-compatible Span with: model_used, tokens_input,
     tokens_output, latency_ms, confidence, guardrail_triggered, screen_diff_type, execution_success.
  2. Persists spans to Room DB (TraceEntity).
  3. Exports batched sessions to a configurable OTEL/Langfuse endpoint when network available.
  4. Exposes SessionMetrics (completion_rate, avg_tokens, model_distribution, total_cost_inr)
     as a StateFlow for the debug panel.
  Ensure all trace data is anonymized: no goal text, no screen HTML in exports — only metadata."
```

---

### Task 17: Chatbot UI with Action & Progress Cards *(NEW v4)*

#### Description
A conversational chat interface as the **primary user entry point** alongside the overlay HUD. Users describe tasks naturally, see real-time progress as chat messages, and interact with structured cards for decisions like restaurant selection, customization choices, and cart review. The overlay (Task 8) remains for live operational monitoring; this chatbot handles conversation, narration, and user decisions.

#### Chat Message Types

```kotlin
sealed class ChatMessage {
    data class UserMessage(val text: String, val timestamp: Long) : ChatMessage()
    data class AgentText(val text: String, val timestamp: Long) : ChatMessage()
    data class ProgressCard(
        val status: String,
        val step: Int,
        val total: Int,
        val currentState: OrderFlowState
    ) : ChatMessage()
    data class ActionCard(
        val title: String,
        val subtitle: String? = null,
        val options: List<CardOption>
    ) : ChatMessage()
    data class CartSummaryCard(
        val items: List<CartItem>,
        val subtotal: Int,
        val deliveryFee: Int,
        val restaurantName: String
    ) : ChatMessage()
    data class ErrorCard(val message: String, val suggestion: String) : ChatMessage()
    data class SuccessCard(val summary: String) : ChatMessage()
}

data class CardOption(
    val id: String,
    val label: String,
    val subtitle: String? = null,
    val badge: String? = null        // "⭐4.5", "30 min", "₹350 avg"
)
```

#### Example Chat Flow

```
User:  "Order chicken biryani under ₹300"

Agent: "Got it! Looking for Chicken Biryani on Swiggy under ₹300..."

       [ProgressCard: Searching for restaurants · Step 1 · SEARCHING]

       [ActionCard: "3 options found — pick one or let me decide:"]
         [Biryani Blues ⭐4.3 · 25 min · ₹280 avg]    [Select]
         [Paradise Biryani ⭐4.4 · 35 min · ₹290 avg] [Select]
         [Behrouz Biryani ⭐4.1 · 30 min · ₹350 avg]  [Select]
         [Agent's best pick]

User selects "Biryani Blues" →

Agent: "Biryani Blues it is! Finding Chicken Biryani on their menu..."

       [ProgressCard: Browsing menu · Step 4 · VIEWING_MENU]
       [ProgressCard: Adding Chicken Dum Biryani (₹249) · Step 5]

       [CartSummaryCard]
         Biryani Blues
         • Chicken Dum Biryani — ₹249
         Subtotal ₹249 + delivery ₹30

       [ActionCard: "Ready to checkout?"]
         [Proceed to Checkout]   [Edit Cart]   [Cancel]
```

#### When Agent Asks vs Decides Autonomously

| Decision | Behavior |
|----------|----------|
| Restaurant selection | Auto-picks best rating+price, shows ActionCard for confirmation |
| Menu item selection | Auto-selects, shows in ProgressCard |
| Customization (spice/size) | ActionCard if ambiguous; auto-selects "default" otherwise |
| Delivery address | **Always** ActionCard — never auto-selects |
| Payment method | **Always** ActionCard + Guardrail — never auto-proceeds |

#### ChatAgentBridge

```kotlin
class ChatAgentBridge {
    val outgoingMessages = MutableSharedFlow<ChatMessage>(replay = 50)
    
    // AgentOrchestrator calls these to push messages to chat
    fun postProgress(state: OrderFlowState, step: Int, total: Int) {
        val label = when (state) {
            OrderFlowState.SEARCHING -> "Searching for restaurants"
            OrderFlowState.BROWSING_RESTAURANTS -> "Browsing restaurants"
            OrderFlowState.VIEWING_MENU -> "Viewing menu"
            OrderFlowState.CART_REVIEW -> "Reviewing cart"
            else -> state.name.replace("_", " ").lowercase()
        }
        outgoingMessages.tryEmit(ChatMessage.ProgressCard(label, step, total, state))
    }
    
    fun postActionCard(title: String, options: List<CardOption>): Deferred<String> {
        outgoingMessages.tryEmit(ChatMessage.ActionCard(title, null, options))
        return userDecisionDeferred  // completes when user taps a CardOption
    }
    
    fun postCartSummary(items: List<CartItem>, subtotal: Int, delivery: Int, restaurant: String) {
        outgoingMessages.tryEmit(ChatMessage.CartSummaryCard(items, subtotal, delivery, restaurant))
    }
}
```

#### Files to Create
```
app/src/main/java/com/rupantar/agent/
└── ui/
    ├── chat/
    │   ├── ChatScreen.kt              (Compose — LazyColumn + input bar)
    │   ├── ChatViewModel.kt
    │   ├── ChatMessage.kt             (sealed class)
    │   ├── UserMessageBubble.kt       (Compose)
    │   ├── AgentMessageBubble.kt      (Compose)
    │   ├── ProgressCard.kt            (Compose)
    │   ├── ActionCard.kt              (Compose — tappable option rows)
    │   ├── CartSummaryCard.kt         (Compose)
    │   ├── SuccessCard.kt             (Compose)
    │   └── ErrorCard.kt               (Compose)
    └── bridge/
        └── ChatAgentBridge.kt
```

#### Claude Code Command
```bash
claude "Implement ChatScreen.kt in Jetpack Compose with:
  - LazyColumn rendering ChatMessage sealed class variants
  - User messages: right-aligned bubble, agent messages: left-aligned with robot icon
  - ProgressCard: horizontal stepper with status label and OrderFlowState badge
  - ActionCard: title text + vertically stacked tappable option rows (label, subtitle, badge)
  - CartSummaryCard: restaurant name, item list, subtotal and delivery fee rows, bold total
  - Input bar pinned at bottom, send button activates on non-empty text
  - Use Material3 components throughout, Card elevation 2dp for action/summary cards
  Also implement ChatAgentBridge.kt connecting AgentOrchestrator events to chat messages
  and collecting user ActionCard selections as Deferred<String>."
```

---


---

### Task 18: Restaurant Selection Engine

#### Covers: Step 14 (Restaurant Selection Logic)

#### Description
When the agent is on a restaurant listing screen (Swiggy home, Zomato search results), it needs to intelligently select the best restaurant based on the user's goal — not just pick the first result. This task implements a scoring engine that weighs rating, price, delivery time, and proximity to the user's stated preferences.

#### Requirements
- Extract restaurant cards from the accessibility tree (name, rating, delivery time, avg price, distance)
- Score each restaurant against user goal constraints (max budget, cuisine type)
- Surface top 3 as ActionCard options for user choice OR auto-select with confidence threshold
- Store selected restaurant name for later verification steps (cart, order confirmation)
- Handle cases where no restaurant meets criteria → notify user and abort or relax constraints

#### Scoring Algorithm

```kotlin
data class RestaurantCandidate(
    val elementId: Int,
    val name: String,
    val rating: Float,        // e.g. 4.2
    val deliveryMinutes: Int, // e.g. 30
    val avgPriceForTwo: Int,  // e.g. 350
    val tags: List<String>    // "Pure Veg", "Offers", etc.
)

class RestaurantSelectionEngine {
    
    fun score(
        candidate: RestaurantCandidate,
        goal: AgentGoal.OrderFood
    ): Float {
        var score = 0f
        
        // Rating (0–0.4): higher is better, normalised to 5.0
        score += (candidate.rating / 5.0f) * 0.4f
        
        // Price fit (0–0.3): closer to budget midpoint = better
        goal.maxBudget?.let { budget ->
            val priceFit = 1.0f - (Math.abs(candidate.avgPriceForTwo - (budget * 0.7f)) / budget)
            score += priceFit.coerceIn(0f, 1f) * 0.3f
        } ?: run { score += 0.15f } // no budget constraint: neutral
        
        // Delivery speed (0–0.2): ≤30min best, ≥60min worst
        val speedScore = 1.0f - ((candidate.deliveryMinutes - 20f) / 40f).coerceIn(0f, 1f)
        score += speedScore * 0.2f
        
        // Preference match (0–0.1): fav restaurant name match
        val prefMatch = if (userPrefs.favoriteRestaurants.any {
            candidate.name.contains(it, ignoreCase = true)
        }) 0.1f else 0f
        score += prefMatch
        
        return score
    }
    
    fun selectOrPresent(
        candidates: List<RestaurantCandidate>,
        goal: AgentGoal.OrderFood,
        chatBridge: ChatAgentBridge
    ): SelectionResult {
        val scored = candidates.map { it to score(it, goal) }
            .sortedByDescending { it.second }
        
        val top = scored.first()
        return if (top.second >= AUTO_SELECT_THRESHOLD) {
            // High confidence — auto-select, show as ProgressCard
            SelectionResult.AutoSelected(top.first, top.second)
        } else {
            // Present top 3 as ActionCard for user choice
            val options = scored.take(3).map { (r, s) ->
                CardOption(r.elementId.toString(), r.name,
                    subtitle = "${r.rating}★ · ${r.deliveryMinutes}min · avg ₹${r.avgPriceForTwo}",
                    badge = if (s == scored.first().second) "Best Match" else null)
            }
            SelectionResult.PresentOptions(options)
        }
    }
    
    companion object { const val AUTO_SELECT_THRESHOLD = 0.75f }
}

sealed class SelectionResult {
    data class AutoSelected(val restaurant: RestaurantCandidate, val confidence: Float) : SelectionResult()
    data class PresentOptions(val options: List<CardOption>) : SelectionResult()
}
```

#### Workflow

```
Agent reaches restaurant listing screen
     │
     ▼
UITreeParser extracts restaurant cards → List<RestaurantCandidate>
     │
     ▼
RestaurantSelectionEngine.selectOrPresent(candidates, goal)
     │
     ├── AutoSelected (confidence ≥ 0.75)
     │      → tap restaurant element
     │      → ChatBridge.postProgress("Selected [name]")
     │
     └── PresentOptions
            → ChatBridge.postActionCard(options)
            → wait for user tap
            → tap selected restaurant element
```

#### Test Cases
```
TC-R-01: Swiggy search results with 5 restaurants, goal "biryani under ₹300" → scores correctly, selects highest-rated within budget
TC-R-02: No restaurant within budget → notifies user "No restaurants found under ₹300, closest is ₹320 at [name]. Proceed?"
TC-R-03: User has "Behrouz Biryani" in favorites and it's available → preference score pushes it to top
TC-R-04: confidence < 0.75 → ActionCard shown with top 3 options
```

#### Files to Create
```
app/src/main/java/com/rupantar/agent/
└── domain/
    ├── RestaurantSelectionEngine.kt
    ├── RestaurantCandidate.kt
    └── SelectionResult.kt
```

#### Claude Code Command
```bash
claude "Implement RestaurantSelectionEngine.kt that:
  1. Parses restaurant cards from ParsedScreen HTML: name, rating (float), deliveryMinutes (int), avgPrice (int)
  2. Scores each candidate: rating (40%), price-fit (30%), delivery speed (20%), preference match (10%)
  3. Auto-selects if top score >= 0.75, else returns top 3 as CardOption list
  4. Handles no-results case with a user-friendly fallback message
  Include unit tests for scoring logic with 5 mock restaurant candidates."
```

---

### Task 19: Menu Navigation & Item Selection

#### Covers: Step 15 (Menu Navigation)

#### Description
Once inside a restaurant, the agent must navigate the menu to find the correct item — respecting price limits, matching the user's request semantically, and scrolling through categories if needed. This is distinct from simply "tapping the first thing that looks right" — Zomato/Swiggy menus have categories, search filters, and multiple variants of the same item.

#### Requirements
- Detect if a menu search box is available → use it for direct item search
- If no search box → scroll through menu sections looking for item
- Match item by name similarity AND price (reject items over maxBudget / quantity)
- Handle item variants (Half / Full / Large) — prefer variant closest to budget
- Detect "Sold Out" or "Unavailable" states → try alternative or notify user
- Track found item's element ID for add-to-cart action

#### Menu Navigation Strategy

```kotlin
class MenuNavigationStrategy {

    // Step 1: Try search if available
    fun findViaSearch(goal: AgentGoal.OrderFood, parsedScreen: ParsedScreen): Int? {
        val searchNode = parsedScreen.nodeMap.values.firstOrNull {
            it.isEditable || (it.contentDescription?.contains("search", true) == true)
        }
        return searchNode?.let {
            parsedScreen.nodeMap.entries.first { (_, n) -> n == it }.key
        }
    }

    // Step 2: Semantic match from current visible items
    fun findInVisibleItems(
        goal: AgentGoal.OrderFood,
        parsedScreen: ParsedScreen
    ): MenuItemMatch? {
        val targetKeywords = goal.item.lowercase().split(" ")
        val maxPrice = goal.maxBudget?.let { it / goal.quantity } ?: Int.MAX_VALUE
        
        return parsedScreen.nodeMap.entries
            .filter { (_, node) -> node.isClickable }
            .mapNotNull { (id, node) ->
                val text = node.text?.toString() ?: return@mapNotNull null
                val nameMatch = targetKeywords.count { text.lowercase().contains(it) }
                    .toFloat() / targetKeywords.size
                
                // Try to extract price from text (e.g. "₹249")
                val price = extractPrice(text)
                
                if (nameMatch >= 0.5f && (price == null || price <= maxPrice)) {
                    MenuItemMatch(id, text, nameMatch, price)
                } else null
            }
            .maxByOrNull { it.nameMatchScore }
    }
    
    private fun extractPrice(text: String): Int? {
        return Regex("₹(\d+)").find(text)?.groupValues?.get(1)?.toIntOrNull()
    }
}

data class MenuItemMatch(
    val elementId: Int,
    val displayText: String,
    val nameMatchScore: Float,
    val price: Int?
)
```

#### Workflow

```
Agent enters restaurant screen
     │
     ▼
MenuNavigationStrategy.findViaSearch() → search box found?
     │
     ├── YES → type goal.item in search box → wait → findInVisibleItems()
     │
     └── NO
          │
          ▼
     Scan visible items → findInVisibleItems()
          │
          ├── Match found with score ≥ 0.5 AND price OK
          │      → Return elementId → ExecutorAgent taps it
          │
          ├── No match on current screen + isScrollable
          │      → Scroll down → re-scan → repeat (max 3 scrolls)
          │
          └── No match after 3 scrolls
                 → ChatBridge: "Couldn't find [item]. Tap to show me where it is."
                 → pause for human guidance
```

#### Price-Limit Enforcement

```kotlin
// Before adding item to cart, verify price does not exceed per-item budget
fun isPriceAcceptable(match: MenuItemMatch, goal: AgentGoal.OrderFood): Boolean {
    val perItemBudget = goal.maxBudget?.let { it / goal.quantity } ?: return true
    return match.price?.let { it <= perItemBudget } ?: true  // if no price found, proceed
}
```

#### Test Cases
```
TC-M-01: Biryani search on Zomato, first item visible → direct match, elementId returned
TC-M-02: Item only after 2 scrolls → agent scrolls and finds it
TC-M-03: "Chicken Biryani Full ₹389" exceeds ₹300/item budget → rejected, tries "Half ₹229"
TC-M-04: Item shows "Sold Out" badge → skipped, looks for alternative
TC-M-05: Menu has search box → uses it instead of scrolling
```

#### Files to Create
```
app/src/main/java/com/rupantar/agent/
└── domain/
    ├── MenuNavigationStrategy.kt
    └── MenuItemMatch.kt
```

#### Claude Code Command
```bash
claude "Implement MenuNavigationStrategy.kt that:
  1. Detects search box in accessibility tree (editable node or contentDesc contains 'search')
  2. If found: returns its elementId for the executor to type into
  3. Scans visible nodes for item name match using keyword overlap (≥50% match)
  4. Extracts price via regex ₹(\d+) from node text
  5. Rejects items over per-item budget (maxBudget / quantity)
  6. Marks sold-out items ('sold out', 'unavailable' in text) as invalid matches
  7. Returns MenuItemMatch or null (triggers scroll-and-retry in orchestrator)"
```

---

### Task 20: Customization Handler

#### Covers: Step 16 (Customization Handling)

#### Description
After tapping a menu item, Swiggy and Zomato often show a customization bottom sheet with options like spice level, portion size, add-ons (extra cheese, egg), and accompaniments. The agent must detect this modal, parse the options, make intelligent choices, and confirm.

#### Requirements
- Detect customization modal opening (screen change with ≤ 5 interactive nodes that look like option selectors)
- Classify options: SINGLE_SELECT (spice level, size), MULTI_SELECT (add-ons), CONFIRM (Add to Cart button)
- Auto-select default/standard options when safe
- Ask user via ActionCard if choice is ambiguous or affects budget significantly
- Dismiss customization if no options are required (single-tap items)

#### Customization Detection

```kotlin
object CustomizationDetector {
    
    // Patterns that indicate a customization modal
    private val CUSTOMIZATION_SIGNALS = listOf(
        Regex("(?i)spice level|extra spicy|mild|medium"),
        Regex("(?i)portion|half|full|large|regular"),
        Regex("(?i)add[ -]?on|extra|add egg"),
        Regex("(?i)customize|customise|choose"),
        Regex("(?i)size:")
    )
    
    fun isCustomizationScreen(parsedScreen: ParsedScreen): Boolean {
        val html = parsedScreen.htmlRepresentation
        return CUSTOMIZATION_SIGNALS.count { it.containsMatchIn(html) } >= 2
    }
    
    fun parseOptions(parsedScreen: ParsedScreen): List<CustomizationGroup> {
        // Group buttons/checkboxes by proximity and label patterns
        // Return structured option groups
    }
}

data class CustomizationGroup(
    val title: String,                    // "Spice Level", "Add-Ons"
    val type: CustomizationType,
    val options: List<CustomizationOption>,
    val required: Boolean
)

data class CustomizationOption(
    val elementId: Int,
    val label: String,                    // "Medium", "Extra Spicy"
    val additionalCost: Int = 0,          // ₹0, ₹20
    val isDefault: Boolean = false
)

enum class CustomizationType { SINGLE_SELECT, MULTI_SELECT }
```

#### Auto-Selection Rules

```kotlin
class CustomizationSelector {
    
    fun select(
        group: CustomizationGroup,
        goal: AgentGoal,
        remainingBudget: Int
    ): CustomizationDecision {
        return when (group.type) {
            SINGLE_SELECT -> {
                // Pick default option, or "Medium" for spice, or cheapest for size
                val default = group.options.firstOrNull { it.isDefault }
                    ?: group.options.firstOrNull { it.label.contains("medium", true) }
                    ?: group.options.minByOrNull { it.additionalCost }
                CustomizationDecision.AutoSelect(default!!)
            }
            MULTI_SELECT -> {
                // Only auto-select if total add-on cost ≤ 10% of remaining budget
                val affordable = group.options.filter { 
                    it.additionalCost == 0 || it.additionalCost <= remainingBudget * 0.1f 
                }
                if (group.required && affordable.isEmpty()) {
                    CustomizationDecision.AskUser(group)
                } else {
                    CustomizationDecision.AutoSelect(affordable.firstOrNull())
                }
            }
        }
    }
}

sealed class CustomizationDecision {
    data class AutoSelect(val option: CustomizationOption?) : CustomizationDecision()
    data class AskUser(val group: CustomizationGroup) : CustomizationDecision()
}
```

#### Workflow

```
Agent taps menu item → screen changes
     │
     ▼
CustomizationDetector.isCustomizationScreen() → true?
     │
     ├── NO → item added directly, proceed to cart check
     │
     └── YES
          │
          ▼
     CustomizationDetector.parseOptions() → List<CustomizationGroup>
          │
          ▼
     For each group:
          CustomizationSelector.select(group, goal, remainingBudget)
          │
          ├── AutoSelect → tap element, post ProgressCard "Selected: [label]"
          └── AskUser   → post ActionCard with options
                          wait for user selection
                          tap selected element
          │
          ▼
     Find "Add to cart" / "Done" button → tap
```

#### Test Cases
```
TC-C-01: Spice level modal appears → auto-selects "Medium"
TC-C-02: Size selection (Half/Full) → picks cheapest that fits budget
TC-C-03: Add-ons modal with paid options → asks user via ActionCard
TC-C-04: No customization modal → proceeds directly
TC-C-05: Required option with all options over budget → notifies user, pauses
```

#### Files to Create
```
app/src/main/java/com/rupantar/agent/
└── domain/
    ├── CustomizationDetector.kt
    ├── CustomizationSelector.kt
    ├── CustomizationGroup.kt
    ├── CustomizationOption.kt
    └── CustomizationDecision.kt
```

#### Claude Code Command
```bash
claude "Implement CustomizationDetector.kt and CustomizationSelector.kt:
  Detector: identifies customization screens by matching 2+ signal patterns
  (spice, portion, add-on, customize keywords) and parses option groups from
  accessibility tree (radio buttons = SINGLE_SELECT, checkboxes = MULTI_SELECT).
  Selector: auto-picks default or medium option for SINGLE_SELECT;
  auto-picks free/cheap add-ons for MULTI_SELECT; falls back to AskUser
  for required groups with costly options. Include test for each case."
```

---

### Task 21: Popup & Interruption Handler

#### Covers: Step 17 (Popup Handling) — as a dedicated, properly architected task

#### Description
Swiggy and Zomato display multiple types of interruption screens that block the ordering flow: promotional offers, app rating requests, notification permission dialogs, location requests, and update prompts. This task implements a dedicated, always-active detection and dismissal layer that runs at the start of every agent step cycle — before reasoning.

This is different from the on-device popup classifier (Task 15), which uses the local model for classification. This task implements the **full detection + action + reporting pipeline** including cases the on-device model misses.

#### Popup Classification

```kotlin
data class PopupClassification(
    val type: PopupType,
    val dismissAction: PopupAction,
    val isBlocking: Boolean  // true = agent cannot proceed without handling
)

enum class PopupType {
    PROMOTIONAL_OFFER,        // "Get 50% off" overlays
    APP_RATING,               // "Enjoying Swiggy? Rate us"
    NOTIFICATION_PERMISSION,  // "Allow notifications"
    LOCATION_PERMISSION,      // "Allow location access"
    APP_UPDATE,               // "A new version is available"
    CART_CONFLICT,            // "Your cart has items from another restaurant"
    SLOT_UNAVAILABLE,         // "Delivery not available now"
    OTP_REQUIRED,             // Human needed
    CAPTCHA,                  // Human needed
    UNKNOWN_BLOCKING          // Unknown but blocking — human needed
}

sealed class PopupAction {
    data class TapButton(val buttonText: String) : PopupAction()
    object Swipe : PopupAction()
    object PressBack : PopupAction()
    data class HumanNeeded(val reason: String) : PopupAction()
}
```

#### Detection Rules per App Module

Each `AppAutomationModule` defines its popup patterns. Core engine then resolves to a `PopupClassification`:

```kotlin
// In SwiggyModule:
override val dismissablePopups = mapOf(
    Regex("(?i)rate (your )?last order|enjoying swiggy") to PopupAction.TapButton("Later"),
    Regex("(?i)enable (push )?notifications?") to PopupAction.TapButton("Not now"),
    Regex("(?i)allow location") to PopupAction.TapButton("Allow once"),
    Regex("(?i)(new )?offer|get \d+% off") to PopupAction.TapButton("Skip"),
    Regex("(?i)update (available|now)") to PopupAction.TapButton("Later"),
    Regex("(?i)your cart has items from another") to PopupAction.TapButton("Start fresh")
)

// Blocking popups that need human:
override val blockingPopups = mapOf(
    Regex("(?i)enter otp|verify (your )?number") to "OTP required",
    Regex("(?i)captcha|verify you're human") to "CAPTCHA detected",
    Regex("(?i)delivery not available|closed") to "Restaurant unavailable"
)
```

#### Popup Handler Pipeline

```kotlin
class PopupHandler(private val appModule: AppAutomationModule) {

    fun detect(parsedScreen: ParsedScreen): PopupDetectionResult {
        val html = parsedScreen.htmlRepresentation
        
        // Check blocking popups first
        appModule.blockingPopups.entries.firstOrNull { (pattern, _) ->
            pattern.containsMatchIn(html)
        }?.let { (_, reason) ->
            return PopupDetectionResult.Blocking(reason)
        }
        
        // Check dismissable popups
        appModule.dismissablePopups.entries.firstOrNull { (pattern, _) ->
            pattern.containsMatchIn(html)
        }?.let { (_, action) ->
            return PopupDetectionResult.Dismissable(action)
        }
        
        return PopupDetectionResult.None
    }
    
    suspend fun handle(result: PopupDetectionResult): Boolean {
        return when (result) {
            is PopupDetectionResult.None -> false  // no popup, continue normally
            is PopupDetectionResult.Dismissable -> {
                when (val action = result.action) {
                    is PopupAction.TapButton -> {
                        val buttonId = findButtonByText(action.buttonText)
                        if (buttonId != null) {
                            actionExecutor.tap(buttonId)
                            observabilityTracer.recordEvent("popup_dismissed", action.buttonText)
                            true
                        } else false
                    }
                    is PopupAction.PressBack -> { actionExecutor.pressBack(); true }
                    else -> false
                }
            }
            is PopupDetectionResult.Blocking -> {
                chatBridge.postMessage("⚠️ ${result.reason}. Please complete this manually.")
                agentOrchestrator.pause()
                true
            }
        }
    }
}

sealed class PopupDetectionResult {
    object None : PopupDetectionResult()
    data class Dismissable(val action: PopupAction) : PopupDetectionResult()
    data class Blocking(val reason: String) : PopupDetectionResult()
}
```

#### Test Cases
```
TC-P-01: "Rate your last order" modal → dismissed with "Later", agent continues
TC-P-02: "Allow notifications" system dialog → dismissed with "Not now"
TC-P-03: "Your cart has items from another restaurant" → taps "Start fresh"
TC-P-04: OTP screen detected → agent pauses, posts "OTP required" to chat
TC-P-05: Promotional offer banner (not full-screen) → correctly ignored (not a blocking popup)
TC-P-06: Unknown full-screen overlay → treated as UNKNOWN_BLOCKING, human notified
```

#### Files to Create
```
app/src/main/java/com/rupantar/agent/
└── domain/
    ├── PopupHandler.kt
    ├── PopupClassification.kt
    ├── PopupType.kt
    ├── PopupAction.kt
    └── PopupDetectionResult.kt
```

#### Claude Code Command
```bash
claude "Implement PopupHandler.kt:
  - Takes AppAutomationModule's dismissablePopups and blockingPopups maps
  - Scans ParsedScreen HTML for pattern matches (dismissable first, then blocking)
  - On dismissable: finds button by text in nodeMap, taps it, returns true
  - On blocking: pauses agent, posts reason to ChatAgentBridge, returns true
  - On none: returns false (caller continues normal step)
  - Records all popup events to ObservabilityTracer
  Write integration test with mock SwiggyModule and 6 popup scenarios."
```

---

### Task 22: Cart Verification Engine

#### Covers: Step 18 (Cart Monitoring)

#### Description
Before proceeding to checkout, the agent must verify the cart contains exactly what the user asked for — correct items, correct quantities, and total price within budget. This prevents the scenario where the agent added the wrong item or duplicate entries. The CartVerificationEngine extracts cart state from the accessibility tree, displays it to the user as a CartSummaryCard, and blocks checkout if discrepancies are found.

#### Requirements
- Detect when agent is on the cart screen (state = CART_REVIEW)
- Extract: item names, quantities, individual prices, subtotal, delivery fee, taxes
- Verify against original goal: correct item names, correct quantity, total ≤ maxBudget
- Display CartSummaryCard in chatbot UI for user review
- Show discrepancy warning if anything is wrong
- Let user confirm, edit, or cancel before proceeding

#### Cart Extraction

```kotlin
data class CartState(
    val restaurantName: String,
    val items: List<CartItem>,
    val subtotal: Int,
    val deliveryFee: Int,
    val taxes: Int,
    val grandTotal: Int
)

data class CartItem(
    val name: String,
    val quantity: Int,
    val unitPrice: Int,
    val totalPrice: Int
)

class CartExtractor {
    
    fun extract(parsedScreen: ParsedScreen): CartState? {
        val html = parsedScreen.htmlRepresentation
        
        // Must be on cart screen
        if (!isCartScreen(html)) return null
        
        // Extract restaurant name
        val restaurantName = extractRestaurantName(html) ?: "Unknown Restaurant"
        
        // Extract cart items using price patterns
        val items = extractCartItems(parsedScreen.nodeMap)
        
        // Extract totals
        val subtotal = extractAmount(html, "(?i)item total|subtotal") ?: 0
        val delivery = extractAmount(html, "(?i)delivery fee|delivery charge") ?: 0
        val taxes = extractAmount(html, "(?i)taxes|gst") ?: 0
        val total = extractAmount(html, "(?i)to pay|grand total|total amount") 
            ?: (subtotal + delivery + taxes)
        
        return CartState(restaurantName, items, subtotal, delivery, taxes, total)
    }
    
    private fun extractAmount(html: String, labelPattern: String): Int? {
        val pattern = Regex("$labelPattern[^₹]*₹(\d+)", RegexOption.IGNORE_CASE)
        return pattern.find(html)?.groupValues?.get(1)?.toIntOrNull()
    }
}
```

#### Verification Against Goal

```kotlin
class CartVerificationEngine {
    
    fun verify(cart: CartState, goal: AgentGoal.OrderFood): CartVerificationResult {
        val issues = mutableListOf<String>()
        
        // Check item is present
        val hasTargetItem = cart.items.any { item ->
            goal.item.lowercase().split(" ").any { keyword ->
                item.name.lowercase().contains(keyword)
            }
        }
        if (!hasTargetItem) issues.add("Target item '${goal.item}' not found in cart")
        
        // Check quantity
        val targetItem = cart.items.firstOrNull { item ->
            goal.item.lowercase().split(" ").any { item.name.lowercase().contains(it) }
        }
        if (targetItem != null && targetItem.quantity < goal.quantity) {
            issues.add("Quantity ${targetItem.quantity} is less than requested ${goal.quantity}")
        }
        
        // Check budget
        goal.maxBudget?.let { budget ->
            if (cart.grandTotal > budget) {
                issues.add("Total ₹${cart.grandTotal} exceeds budget ₹$budget")
            }
        }
        
        return if (issues.isEmpty()) {
            CartVerificationResult.Valid(cart)
        } else {
            CartVerificationResult.Invalid(cart, issues)
        }
    }
}

sealed class CartVerificationResult {
    data class Valid(val cart: CartState) : CartVerificationResult()
    data class Invalid(val cart: CartState, val issues: List<String>) : CartVerificationResult()
}
```

#### Workflow

```
Agent reaches cart screen (OrderStateMachine → CART_REVIEW)
     │
     ▼
CartExtractor.extract(parsedScreen) → CartState
     │
     ▼
CartVerificationEngine.verify(cart, goal) 
     │
     ├── Valid
     │      → ChatBridge.postCartSummary(cart)
     │      → ChatBridge.postActionCard("Looks good — proceed to checkout?",
     │          ["Proceed to Checkout", "Edit Cart", "Cancel"])
     │      → wait for user confirmation
     │
     └── Invalid
            → ChatBridge.postCartSummary(cart)
            → ChatBridge.postMessage("⚠️ Issues found: [issues]")
            → ChatBridge.postActionCard("What would you like to do?",
                ["Fix automatically", "Edit manually", "Cancel order"])
```

#### Test Cases
```
TC-CV-01: Cart has correct item × correct quantity under budget → Valid, CartSummaryCard shown
TC-CV-02: Cart has wrong item (different variant was added) → Invalid, issue listed
TC-CV-03: Cart quantity is 1 but user asked for 2 → Invalid, "Add one more" suggested
TC-CV-04: Grand total ₹520 but budget was ₹400 → Invalid, "Over budget by ₹120" shown
TC-CV-05: Cart screen not detected → CartExtractor returns null, orchestrator retries
```

#### Files to Create
```
app/src/main/java/com/rupantar/agent/
└── domain/
    ├── CartExtractor.kt
    ├── CartVerificationEngine.kt
    ├── CartState.kt
    ├── CartItem.kt
    └── CartVerificationResult.kt
```

#### Claude Code Command
```bash
claude "Implement CartExtractor.kt and CartVerificationEngine.kt:
  Extractor: parses cart screen HTML/accessibility tree to extract restaurant name,
  list of CartItem(name, quantity, unitPrice), and total amounts (subtotal, delivery, taxes, grand total).
  Use regex patterns for ₹(\d+) extraction and label matching.
  Verifier: checks CartState against AgentGoal.OrderFood for item presence,
  quantity match, and budget compliance. Returns Valid or Invalid(issues list).
  Include 5 unit tests covering all verification scenarios."
```

---

### Task 23: Address & Checkout Manager

#### Covers: Steps 19 & 20 (Address Management + Checkout Execution)

#### Description
The final mile of the ordering flow: address selection and checkout. This task handles presenting saved addresses as an ActionCard for user selection, navigating the checkout screen, and enforcing that **payment confirmation is always a human action** — never automated.

#### Requirements
- Detect address selection screen
- Extract saved addresses from accessibility tree
- Present as ActionCard — **never auto-select address**
- After address selection: detect payment options screen
- Extract payment methods (UPI, card, wallet, COD)
- Present payment methods as ActionCard — **never auto-select**
- Tap "Place Order" or "Pay Now" only after explicit user confirmation via guardrail
- Detect order confirmation screen and post SuccessCard to chat

#### Address Extraction & Selection

```kotlin
data class DeliveryAddress(
    val elementId: Int,
    val label: String,          // "Home", "Office", "Add new address"
    val addressText: String,    // "123, Hitech City, Hyderabad"
    val isDefault: Boolean = false
)

class AddressManager {
    
    fun extractAddresses(parsedScreen: ParsedScreen): List<DeliveryAddress> {
        return parsedScreen.nodeMap.entries
            .filter { (_, node) ->
                node.isClickable &&
                (node.text?.contains(Regex("(?i)home|office|work|add.*address|saved")) == true ||
                 node.contentDescription?.contains(Regex("(?i)address|location")) == true)
            }
            .map { (id, node) ->
                val text = node.text?.toString() ?: ""
                DeliveryAddress(
                    elementId = id,
                    label = extractAddressLabel(text),
                    addressText = text,
                    isDefault = userPreferences.preferredDeliveryAddress?.let { 
                        text.contains(it, ignoreCase = true) 
                    } ?: false
                )
            }
    }
    
    // ALWAYS present to user — never auto-select
    fun presentAddressOptions(addresses: List<DeliveryAddress>): List<CardOption> {
        return addresses.map { addr ->
            CardOption(
                id = addr.elementId.toString(),
                label = addr.label,
                subtitle = addr.addressText.take(50),
                badge = if (addr.isDefault) "Preferred" else null
            )
        }
    }
}
```

#### Payment Screen Handler

```kotlin
data class PaymentMethod(
    val elementId: Int,
    val type: PaymentType,
    val label: String,          // "Google Pay", "HDFC Debit Card ••••1234"
    val isPreferred: Boolean
)

enum class PaymentType { UPI, CARD, WALLET, CASH_ON_DELIVERY, EMI }

class PaymentHandler {
    
    fun extractPaymentMethods(parsedScreen: ParsedScreen): List<PaymentMethod> {
        // Extract available payment options from accessibility tree
        // Mark preferred based on UserPreferences
    }
    
    // ALWAYS ask user — never auto-select payment
    fun presentPaymentOptions(methods: List<PaymentMethod>): ActionCard {
        return ActionCard(
            title = "How would you like to pay?",
            subtitle = "Agent will NOT proceed without your selection",
            options = methods.map { method ->
                CardOption(
                    id = method.elementId.toString(),
                    label = method.label,
                    badge = if (method.isPreferred) "Last used" else null
                )
            }
        )
    }
}
```

#### Checkout Workflow

```kotlin
// This entire flow is sequential and every step requires either human input or guardrail confirmation

class CheckoutManager {
    suspend fun execute(session: AgentSession): CheckoutResult {
        
        // PHASE 1: Address Selection (always human)
        val addresses = addressManager.extractAddresses(currentScreen)
        val addressOptions = addressManager.presentAddressOptions(addresses)
        val selectedAddressId = chatBridge.requestUserDecision(
            "Choose your delivery address:",
            addressOptions
        ).await()
        actionExecutor.tap(selectedAddressId.toInt())
        
        // PHASE 2: Payment Selection (always human)
        waitForScreenTransition()
        val payments = paymentHandler.extractPaymentMethods(currentScreen)
        val selectedPaymentId = chatBridge.requestUserDecision(
            "Choose payment method:",
            paymentHandler.presentPaymentOptions(payments).options
        ).await()
        actionExecutor.tap(selectedPaymentId.toInt())
        
        // PHASE 3: Place Order (guardrail = mandatory confirmation)
        waitForScreenTransition()
        val placeOrderButton = findPlaceOrderButton(currentScreen)
        // GuardrailChecker will intercept this tap and force confirmation overlay
        actionExecutor.tap(placeOrderButton)  // triggers guardrail
        
        // PHASE 4: Detect order confirmation
        return waitForOrderConfirmation()
    }
    
    private suspend fun waitForOrderConfirmation(): CheckoutResult {
        val maxWait = 30_000L
        val start = System.currentTimeMillis()
        while (System.currentTimeMillis() - start < maxWait) {
            val screen = accessibilityService.captureCurrentScreen()
            if (isOrderConfirmation(screen)) {
                val orderId = extractOrderId(screen)
                chatBridge.postSuccessCard("Order placed! ID: $orderId")
                userPreferenceStore.recordSuccessfulOrder(session.selectedRestaurant, session.orderedItems)
                return CheckoutResult.Success(orderId)
            }
            delay(1000)
        }
        return CheckoutResult.Timeout
    }
}

sealed class CheckoutResult {
    data class Success(val orderId: String) : CheckoutResult()
    object Timeout : CheckoutResult()
    data class Failed(val reason: String) : CheckoutResult()
}
```

#### Test Cases
```
TC-CH-01: Address screen with 3 saved addresses → ActionCard shown with all 3, preferred badge on "Home"
TC-CH-02: No saved addresses → shows "Add new address" option + human guidance message
TC-CH-03: Payment screen → UPI, Card, COD shown as ActionCard, user selects UPI
TC-CH-04: "Place Order" button → GuardrailChecker intercepts, approval dialog shown
TC-CH-05: User cancels at payment step → session ends gracefully, SuccessCard not shown
TC-CH-06: Order confirmation screen detected within 10s → SuccessCard posted with order ID
TC-CH-07: No confirmation after 30s → timeout, user asked to check manually
```

#### Files to Create
```
app/src/main/java/com/rupantar/agent/
└── domain/
    ├── AddressManager.kt
    ├── PaymentHandler.kt
    ├── CheckoutManager.kt
    ├── DeliveryAddress.kt
    ├── PaymentMethod.kt
    └── CheckoutResult.kt
```

#### Claude Code Command
```bash
claude "Implement AddressManager.kt, PaymentHandler.kt, and CheckoutManager.kt:
  AddressManager: extracts delivery address nodes from ParsedScreen,
  marks preferred address using UserPreferences.preferredDeliveryAddress,
  returns List<CardOption> for ChatAgentBridge (never auto-selects).
  PaymentHandler: extracts payment method nodes (UPI/card/COD/wallet by text pattern),
  marks 'Last used' from UserPreferences, returns ActionCard (never auto-selects).
  CheckoutManager: orchestrates 4-phase checkout: address → payment → place order 
  (guardrail required) → wait for confirmation. Posts SuccessCard on confirmed.
  Implement all 7 test cases."
```

---
### Full Pipeline Sequence Diagram (v4 FINAL)

```
User submits goal (via ChatScreen — v4)
     │
     ▼
ComplianceManager.runChecks() → AgentMode
UserPreferenceStore.load() → inject into Planner prompt (v4)
GoalParser → AgentGoal
AppModuleRegistry.get(targetApp) → AppAutomationModule (v4)
AppLauncher.launch(targetApp)
     │
     ▼
PlannerAgent.plan(goal, userPrefs) → AgentPlan   ← v4 (runs once, Sonnet)
     │
     ▼
══════════════════ AGENT LOOP (per step) ══════════════════
     │
     ▼
[PERCEPTION PHASE]
AgentAccessibilityService.captureTree()
WindowSecurityDetector → SecureScreenClass
OrderStateMachine.inferState(html) → state (v4 tracking)
ChatAgentBridge.postProgress(state, step) → ChatScreen updates (v4)
     │
     ├── SERVICE_REVOKED → ComplianceManager.showAlert() → STOP
     ├── FULL_BLACKOUT   → HumanHandoff("Payment screen")
     └── Continue
          │
          ▼
     UITreeParser.parse(root)
     SemanticPruner.prune()              ← 48–55% token reduction
     SensitiveDataRedactor.redact()      ← zero PII in API call

[DIFF PHASE]
     ScreenDiffEngine.compare(prev, curr)
          ├── IDENTICAL/TRIVIAL → skip, loop
          ├── MINOR → DiffHint injected
          └── SIGNIFICANT/NEW_SCREEN → full cycle

[ON-DEVICE PHASE]
     OnDeviceLayer.preProcess()
          ├── Popup detected → ActionExecutor.dismiss() → loop (no API)
          ├── Network offline → OnDeviceFullReasoner → AgentAction
          └── Complexity hint → ModelRouter

[SELF-CRITIQUE PHASE — every 3 steps] (v4)
     SelfCritiqueEngine.critique(goal, plan, recentSteps, currentState)
          ├── CONTINUE → proceed
          ├── REVISE_PLAN → update AgentPlan.currentStep
          ├── GO_BACK → execute BACK action
          └── HUMAN_HANDOFF → pause, post ErrorCard to chat

[REASONING PHASE]
     ElementRanker.rank(candidates, goal, planStep) → sorted nodes (v4)
     ModelRouter.selectTier() → FAST | SONNET
     PromptBuilder.build(screen, diffHint, plan, last8Steps)
     [Claude Sonnet 4.6 | Gemini Flash 2.5].sendMessage()
     ResponseParser → AgentAction

[ACTION PHASE]
     GuardrailChecker.evaluate(action)
          ├── requires_approval → ChatAgentBridge.postActionCard() (v4)
          │                       + OverlayApprovalDialog
          └── auto → proceed
               │
               ▼
          ActionExecutor.execute(action, nodeMap)
               ├── SUCCESS → continue
               └── FAILURE → ErrorRecoveryManager.recover()

[OBSERVABILITY PHASE]
     ObservabilityTracer.recordStep(step)
     UserPreferenceStore.recordIfCompleted() (v4)
     ChatAgentBridge.postSuccess() on COMPLETED (v4)

SessionManager.addStep() → loop
══════════════════════════════════════════════════════════
```

```
User submits goal
     │
     ▼
ComplianceManager.runChecks() → AgentMode
GoalParser → AgentGoal
AppLauncher.launch(targetApp)
     │
     ▼
══════════════════ AGENT LOOP (per step) ══════════════════
     │
     ▼
[PERCEPTION PHASE]
AgentAccessibilityService.captureTree()
WindowSecurityDetector → SecureScreenClass
     │
     ├── SERVICE_REVOKED → ComplianceManager.showAlert() → STOP
     ├── FULL_BLACKOUT   → HumanHandoff("Payment screen")
     └── Continue
          │
          ▼
     UITreeParser.parse(root)
     SemanticPruner.prune()         ← 48–55% token reduction
     SensitiveDataRedactor.redact() ← zero PII in API call
          │
          ├── NORMAL + sparse? → ScreenshotEngine (vision fallback)
          └── Otherwise → use text HTML
     
[REASONING PHASE]
ModelRouter.selectTier() → FAST | SONNET
PromptBuilder.build(redactedScreen, goal, last8Steps)
[Claude Sonnet | Gemini Flash].sendMessage()
ResponseParser → AgentAction

[ACTION PHASE]
GuardrailChecker.evaluate(action)
     ├── requires_approval → OverlayApprovalDialog → wait for user
     └── auto → proceed
          │
          ▼
     ActionExecutor.execute(action, nodeMap)
          ├── SUCCESS → SessionManager.addStep() → loop
          └── FAILURE → ErrorRecoveryManager.recover()
                         ├── Recoverable → retry → loop
                         └── Unrecoverable → SESSION_FAILED → HumanHandoff

══════════════════════════════════════════════════════════
```

### Thread Model

```
Main Thread:        Overlay UI, Compose state updates
Service Thread:     AccessibilityService events
IO Dispatcher:      Claude/Gemini API calls, Room DB, screenshot capture
Default Dispatcher: UI tree parsing, semantic pruning, HTML serialization

Coroutine Scopes:
  serviceScope  → tied to AccessibilityService lifecycle
  sessionScope  → new scope per session, cancelled on stop/fail
  overlayScope  → tied to WindowManager overlay lifecycle
```

---

## 6. Data Models

```kotlin
// Session
data class AgentSession(
    val id: String = UUID.randomUUID().toString(),
    val goal: String,
    val targetApp: TargetApp,
    val startTime: Long,
    var status: SessionStatus,
    val agentMode: AgentMode,
    val steps: MutableList<SessionStep> = mutableListOf()
)

data class SessionStep(
    val stepNumber: Int,
    val screenHtml: String,           // pruned + redacted — safe to log
    val secureClass: SecureScreenClass,
    val actionTaken: AgentAction,
    val executionResult: ExecutionResult,
    val llmReasoning: String,
    val modelUsed: ModelTier,
    val inputTokens: Int,
    val outputTokens: Int,
    val timestamp: Long
)

// Actions
data class AgentAction(
    val type: ActionType,
    val elementId: Int?,
    val value: String?,
    val scrollDirection: ScrollDirection?,
    val coordinates: Pair<Float, Float>?,
    val requiresApproval: Boolean,
    val reasoning: String,
    val confidence: Float
)

enum class ActionType {
    TAP, TYPE, SCROLL, BACK, HOME, WAIT,
    TASK_COMPLETE, BLOCKED, UNKNOWN
}

// Screen
data class ParsedScreen(
    val htmlRepresentation: String,
    val nodeMap: Map<Int, AccessibilityNodeInfo>,
    val activePackage: String,
    val screenTitle: String,
    val secureClass: SecureScreenClass,
    val isWebView: Boolean,
    val rawNodeCount: Int,
    val prunedNodeCount: Int,
    val timestamp: Long
)

data class RedactedScreen(
    val redactedHtml: String,
    val nodeMap: Map<Int, AccessibilityNodeInfo>,
    val secureClass: SecureScreenClass,
    val redactedNodeIds: List<Int>
)

// Enums
enum class SessionStatus { RUNNING, COMPLETED, FAILED, PAUSED, BLOCKED, HUMAN_HANDOFF }
enum class TargetApp(val packageName: String) {
    SWIGGY("in.swiggy.android"), ZOMATO("com.application.zomato")
}
enum class ModelTier { FAST, SONNET }
enum class LoopType { NONE, SOFT, HARD }
```

---

## 7. API Contracts

### Claude API Request (with system prompt caching)

```json
{
  "model": "claude-sonnet-4-20250514",
  "max_tokens": 512,
  "system": [
    {
      "type": "text",
      "text": "<system prompt>",
      "cache_control": {"type": "ephemeral"}
    }
  ],
  "messages": [
    {
      "role": "user",
      "content": "Goal: ...\n\nScreen class: NORMAL\n\nCurrent screen:\n<HTML>"
    },
    {
      "role": "assistant",
      "content": "{\"action\":\"tap\",\"element_id\":4,...}"
    },
    {
      "role": "user",
      "content": "Goal: ...\n\nScreen class: NORMAL\n\nCurrent screen:\n<updated HTML>"
    }
  ]
}
```

**Prompt caching note:** Using `cache_control: ephemeral` on the system prompt saves ~60% on system prompt tokens for sessions > 5 steps.

### Internal Event Bus

```kotlin
sealed class AgentEvent {
    data class ScreenChanged(val packageName: String, val secureClass: SecureScreenClass) : AgentEvent()
    data class ActionDecided(val action: AgentAction, val modelUsed: ModelTier) : AgentEvent()
    data class GuardrailTriggered(val action: AgentAction, val nodeText: String) : AgentEvent()
    data class ActionExecuted(val result: ExecutionResult) : AgentEvent()
    data class SecureScreenDetected(val classification: SecureScreenClass) : AgentEvent()
    data class SessionCompleted(val session: AgentSession) : AgentEvent()
    data class HumanNeeded(val reason: String, val canResume: Boolean) : AgentEvent()
    data class ComplianceDegraded(val mode: AgentMode, val reason: String) : AgentEvent()
}
```

---

## 8. Permissions & Security

### Permissions Summary

| Permission | Reason | When Requested |
|------------|--------|----------------|
| `BIND_ACCESSIBILITY_SERVICE` | Read UI tree + perform actions | Onboarding |
| `SYSTEM_ALERT_WINDOW` | Floating overlay | Onboarding |
| `FOREGROUND_SERVICE` | Keep agent alive during session | First session start |
| `INTERNET` | Claude/Gemini API calls | Install time |
| `MEDIA_PROJECTION` | Screenshot fallback only | On-demand, when triggered |

### Security Architecture

- **API Keys:** EncryptedSharedPreferences (Android Keystore)
- **Session logs:** Room DB stores only pruned + redacted HTML — never raw tree
- **Screenshots:** In-memory only, never persisted to disk
- **Data in transit:** TLS only; sensitive data redacted before transmission

### Prominent Disclosure Dialog (Required by Play Policy)

Before enabling Accessibility Service, show a non-dismissable dialog:

```
"[App Name] uses the Accessibility Service to:
  • Read the current screen of Swiggy and Zomato apps
  • Perform taps, scrolls, and text input on your behalf
  • Display a floating overlay while operating

Screen content is processed by Claude AI (Anthropic API).
Sensitive fields (passwords, OTPs, card numbers) are automatically
hidden before any data is sent to the AI.

By continuing, you consent to this usage and our Privacy Policy."

[Decline]    [I Understand — Continue]
```

### India DPDP Act Compliance (2023)
- No PII stored or transmitted without redaction
- User consent captured in prominent disclosure
- Session data deletable on user request
- API calls do not include device identifiers

---

## 9. Testing Strategy

### Unit Tests

| Component | Test Focus |
|-----------|------------|
| SemanticPruner | Token reduction ≥ 48% on mock Swiggy trees; no interactive nodes dropped |
| SensitiveDataRedactor | All PII patterns redacted; nodeMap intact |
| SecureScreenHandler | All 3 secure scenarios correctly classified |
| GuardrailChecker | All high-stakes patterns trigger; normal taps pass through |
| ModelRouter | 10 scenario types route to correct tier |
| LoopDetector | Hard/soft loops detected; no false positives |
| ResponseParser | Valid JSON, malformed JSON, partial output |
| ComplianceManager | Correct AgentMode for Android 13, 14, 16 scenarios |
| ScreenDiffEngine | IDENTICAL/TRIVIAL/MINOR/SIGNIFICANT correctly classified for 15 screen pairs *(v3)* |
| OnDevicePopupClassifier | 10 popup types correctly classified in < 50ms *(v3)* |
| ObservabilityTracer | All step fields captured; no PII in exported spans *(v3)* |

### Integration Tests

| Scenario | Method |
|----------|--------|
| Full order on Swiggy (emulator) | Espresso + mock Claude responses |
| FLAG_SECURE screen → text-only reasoning | Inject mock secure window |
| ACCESSIBILITY_DATA_PRIVATE_YES node | Android 14 emulator + mock node |
| Guardrail fires on "Place Order" | Verify approval dialog shown |
| Advanced Protection Mode → SUPERVISED_ONLY | Mock ComplianceManager |
| 70% of nav steps use FAST model | Assert ModelTier in SessionStep log |
| No PII in API request | OkHttp interceptor + assert no patterns |
| TRIVIAL diff events → LLM call skipped | Assert no API call in 30% of events *(v3)* |
| Popup dismissed on-device in < 50ms | Mock "Rate order" screen, time response *(v3)* |
| Session traces exported to Langfuse | Mock Langfuse endpoint, assert all fields *(v3)* |

### Manual Test Cases

```
TC-01: Order 1 Veg Biryani from any restaurant on Swiggy under ₹300
TC-02: Agent dismisses "Rate your order" popup and continues
TC-03: Agent reaches payment screen → pauses, shows secure screen notice
TC-04: Agent reaches "Place Order" → shows guardrail approval dialog
TC-05: User rejects guardrail → agent proposes alternative (go back to cart)
TC-06: Zomato: search "pizza", open first result, add 1 item to cart
TC-07: Loop detection: mock same action 3x → recovery triggered
TC-08: Advanced Protection Mode active → SUPERVISED_ONLY shown at startup
TC-09: Avg input tokens per step < 1500 (verified via session logs)
TC-10: OTP screen → agent pauses, shows "OTP required" in overlay
TC-11: Animation frames between steps → diff engine skips LLM call *(v3)*
TC-12: Disable wifi mid-session → offline mode activates, on-device model takes over *(v3)*
TC-13: Open debug panel → all step traces visible with cost/latency *(v3)*
TC-14: Langfuse dashboard shows session trace after task completion *(v3)*
```

---

## 10. Cost & Performance Optimization

### Token Cost Breakdown (Per Session — Simple 12-Step Order)

| Metric | v1 (Sonnet only, no pruning) | v2 (Routing + Pruning) | v3 (+ Diff + On-Device) | Savings vs v1 |
|--------|------------------------------|------------------------|--------------------------|---------------|
| Avg input tokens/step | 4,800 | ~900 | ~620 | ~87% |
| % steps using FAST model | 0% | ~70% | ~70% | — |
| % steps skipped (diff) | 0% | 0% | ~30% | — |
| % popups handled on-device | 0% | 0% | ~100% | — |
| Cost per session estimate | ₹10–15 | ₹2–4 | ₹1.20–2.50 | ~85% |

### Six Key Optimizations (v3)

**1. Semantic Pruning (Task 2)**
Cuts token input by 48–55% on average per step by removing non-actionable nodes.

**2. System Prompt Caching**
`cache_control: ephemeral` on system prompt saves ~60% on prompt tokens for sessions > 5 steps.

**3. Model Routing (Task 5)**
Routes ~70% of navigation steps to Gemini Flash or Claude Haiku (~₹0.10/step vs ₹0.40/step for Sonnet).

**4. Screen Diff + Deduplication (Task 14) ← v3**
Skips 25–35% of all LLM calls for trivial/identical screens. On MINOR diffs, sends only the changed elements, reducing tokens ~40% for those steps.

**5. On-Device Popup Handling (Task 15) ← v3**
Dismisses common popups (rate order, notifications, updates) in < 50ms with zero API cost. Eliminates ~10–15% of cloud LLM calls.

**6. Sliding Window + Summarization**
Keep last 8 steps in context. Summarize steps 1–(N-8) into one sentence to prevent context blowout on complex orders.

---

## 11. Deployment Plan

### Phase 1 — Internal APK (Weeks 1–6)
**Goal:** Working prototype, 60% task completion on Swiggy

Tasks: 1, 2, 3, 5 (Sonnet only), 6, 7, 8, 9, 10, 12, 16 (local tracing only)

**Distribution:** Direct APK via Google Drive to 5 testers.  
**Android 13+ install note:** Testers should install via ADB or SAI (session-based installer).

### Phase 2 — Zomato + Full Features (Weeks 7–12)
**Goal:** 75% task completion on both apps, ₹2–3/task

Tasks to add: 4, 5 (model routing), 11, 13, 14 (screen diff), 15 (on-device popups)

Additions:
- Zomato UI tree mapping + Gemini Flash routing
- Full token optimization (pruning + caching + diff deduplication)
- On-device popup handler (Task 15)
- Langfuse self-hosted setup for observability export

### Phase 3 — Enterprise / B2B via MDM (Weeks 13–20)
**Goal:** Stable deployment for business users

- Package as enterprise APK for MDM (Intune / Jamf)
- Multi-account support
- Bulk order workflows
- Full observability dashboard for ops team
- Cost per user billing integration

### Phase 4 — Play Store (Weeks 21+)
Three viable distribution strategies:

| Strategy | Viability | Effort |
|----------|-----------|--------|
| Supervised-mode only (user approves every step) | Medium — may satisfy "not autonomous" | Low |
| Accessibility framing for motor-impaired users | High if genuine UX investment made | High |
| Google Play for Work (private enterprise channel) | High — bypasses consumer policy | Medium |

---

## Claude Code — Quick Start Commands (v3 FINAL)

```bash
# Project setup
claude "Create Android project in Kotlin with MVVM, Hilt, Room, Retrofit, Compose.
        Modules: :app, :service, :perception, :reasoning, :action, :session, 
                 :security, :overlay, :ondevice, :observability"

# Task 1 — Accessibility Service
claude "Implement AgentAccessibilityService.kt with WindowSecurityDetector.
        Filter events to Swiggy and Zomato package names only.
        Detect FLAG_SECURE on active window. Emit ScreenChangedEvent with SecureScreenClass."

# Task 2 — Parser + Pruning
claude "Implement UITreeParser.kt and SemanticPruner.kt.
        Pruner must discard: invisible nodes, empty non-interactive nodes, duplicate siblings.
        Output HTML with sequential IDs for interactive nodes only. Target < 1500 tokens."

# Task 3 — Secure Screen Handler
claude "Implement SecureScreenHandler.kt classifying screens into:
        NORMAL, PARTIAL_SECURE, FULL_BLACKOUT, PRIVATE_FIELDS, SERVICE_REVOKED.
        Detect FLAG_SECURE via AccessibilityWindowInfo.
        Detect ACCESSIBILITY_DATA_PRIVATE_YES on Android 14+ via node attributes."

# Task 5 — Reasoning + Model Router
claude "Implement LLMReasoningEngine.kt with ModelRouter.
        Route to Gemini Flash for steps with ≤ 8 nodes and no comparison needed.
        Route to claude-sonnet-4-6 for complex reasoning.
        Include ephemeral cache_control on system prompt."

# Task 6 — Action Executor + Guardrails
claude "Implement ActionExecutor.kt with GuardrailChecker.
        Intercept actions matching: Place Order, Pay Now, Confirm, Proceed to Pay.
        On guardrail trigger: emit GuardrailTriggeredEvent, pause execution."

# Task 12 — Redaction Layer
claude "Implement SensitiveDataRedactor.kt.
        Redact by resource-id patterns: password, otp, cvv, upi-pin.
        Redact by text patterns: 10-digit phones, card numbers, 6-digit OTPs, PAN.
        Return RedactedScreen with original nodeMap preserved for action use."

# Task 13 — Compliance Manager
claude "Implement ComplianceManager.kt.
        Check: Android version, accessibility granted, sideload restriction (Android 13+),
        Advanced Protection Mode (Android 16+).
        Return ComplianceReport with AgentMode: FULL_AUTO | SUPERVISED_ONLY | DEGRADED."

# Task 14 — Screen Diff Engine (v3)
claude "Implement ScreenDiffEngine.kt that:
  1. SHA-256 hash of pruned HTML — IDENTICAL if matched.
  2. Levenshtein similarity ratio → TRIVIAL(>90%) / MINOR(70-90%) / SIGNIFICANT(<70%) / NEW_SCREEN.
  3. On MINOR: identify changed node IDs by diffing nodeMap text content.
  4. Return ScreenDiffResult with changeType, changedNodeIds, similarityScore.
  Implement DiffHintBuilder.kt formatting diff as structured prompt injection string."

# Task 15 — On-Device LLM (v3)
claude "Implement OnDeviceModelManager.kt using Google AI Edge MediaPipe LLM Inference API
        with Gemma 3 1B q4. Include:
        - RAM check on init (disable if < 6GB free RAM)
        - Async model loading with download progress callback
        - OnDevicePopupClassifier: classify popup presence + dismiss button text, < 50ms
        - OnDeviceComplexityClassifier: SIMPLE vs COMPLEX output in ≤ 5 tokens
        - Graceful fallback if GPU unavailable → CPU inference"

# Task 16 — Observability (v3)
claude "Implement ObservabilityTracer.kt that:
  1. Records each SessionStep as OTEL-compatible Span: model_used, tokens_input/output,
     latency_ms, confidence, guardrail_triggered, screen_diff_type, execution_success.
  2. Persists to Room DB (TraceEntity).
  3. Exports batched sessions to configurable Langfuse/OTEL endpoint when network available.
  4. Exposes SessionMetrics as StateFlow for debug panel.
  Anonymize exports: no goal text, no screen HTML — metadata only."
```

---

## Complete Task Summary

### All 23 Tasks at a Glance

| # | Task | Covers (Spec Steps) | Priority |
|---|------|---------------------|----------|
| 1 | Project Setup & Accessibility Service | Steps 1, 7 | P0 |
| 2 | UI Tree Parser + Semantic Pruning + Grounding | Steps 8, 9, 32 | P0 |
| 3 | Secure Screen Handler | Android 12+ FLAG_SECURE | P0 |
| 4 | Screenshot & Vision Fallback | Steps 30, 31 | P1 |
| 5 | LLM Reasoning — Planner, Executor, Router, Ranker | Steps 6, 10, 27, 33, 34, 35, 36 | P0 |
| 6 | Action Executor + Guardrails + Validation | Steps 11, 24, 37 | P0 |
| 7 | Session Memory + State Machine + User Preferences | Steps 12, 38, 39 | P0 |
| 8 | Overlay UI + Thought Transparency | (architectural) | P0 |
| 9 | Goal & Intent Manager | Step 5 | P0 |
| 10 | App Launcher + Multi-App Module Architecture | Steps 13, 40 | P0 |
| 11 | Error Recovery + Retry + Self-Critique | Step 22 | P0 |
| 12 | Sensitive Data Redaction | Step 24 (security) | P0 |
| 13 | Platform Compliance Manager | Step 26 + Android 13-16 | P1 |
| 14 | Screen Diff & Deduplication Engine | Step 23 (performance) | P1 |
| 15 | On-Device LLM — MediaPipe + llama.cpp | Steps 3, 31 | P1 |
| 16 | Agent Observability & Tracing | Steps 25, 38 | P1 |
| 17 | Chatbot UI + ActionCards + ProgressCards | Steps 4, 21 | P0 |
| 18 | Restaurant Selection Engine | **Step 14** | P0 |
| 19 | Menu Navigation & Item Selection | **Step 15** | P0 |
| 20 | Customization Handler | **Step 16** | P0 |
| 21 | Popup & Interruption Handler | **Step 17** | P0 |
| 22 | Cart Verification Engine | **Step 18** | P0 |
| 23 | Address & Checkout Manager | **Steps 19, 20** | P0 |

### Evolution Summary

| Area | v1 | v2 | v3 | v4 | COMPLETE |
|------|----|----|----|----|----------|
| Tasks | 10 | 13 | 16 | 17 | **23** |
| UI | Overlay | + Transparency | + Debug Panel | + Chatbot UI | Same |
| Reasoning | Single LLM | Router | Same | + Planner/Ranker | Same |
| Domain Logic | None | None | None | None | **6 domain tasks: selection, menu, customization, popup, cart, checkout** |
| State Tracking | None | None | None | StateMachine | Same |
| User Memory | None | None | None | Preferences | Same |
| On-Device LLM | None | None | MediaPipe | + llama.cpp | Same |
| Observability | None | None | Langfuse/OTEL | Same | Same |
| Security | Keys | Redaction | Same | Same | Same |
| Cost (estimate) | ₹10-15 | ₹2-4 | ₹1.20-2.50 | ~₹1-2 | Same |
| Step 14-20 coverage | ❌ | ❌ | ❌ | ❌ | **✅ Full coverage** |
---

*Document Version: COMPLETE | March 2026 | Rupantar Technologies*  
*23 tasks covering all 40 steps from reviewed spec. Built for Claude Code agentic team.*  
*Research: DroidRun #1 AndroidWorld benchmark · DroidAgent self-critique research · Google AI Edge LiteRT-LM · OTEL+Langfuse observability standards 2025-2026*
*v4 selective additions from comparative spec review: Chatbot UI · Planner/Executor/Ranker architecture · OrderStateMachine · UserPreferenceStore · SelfCritiqueEngine · Multi-App Module structure · llama.cpp alternative runtime*  
*Rejected from reviewed spec: all-on-device reasoning · rigid pre-planned sequences · state machine as control layer*
