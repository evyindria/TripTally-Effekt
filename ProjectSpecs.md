# Idea 1:
# TripTally: Vacation Expense Tracker & Settlement App

TripTally helps groups of travelers easily track shared vacation expenses, view individual net balances, and automatically compute a clear, minimal set of cash transfers to settle all debts at the end of the trip.
It could later be a client-side web application built entirely in Effekt using the `js-web` backend.

## Must-have

- **Participant Management**: Add and list travelers participating in the trip.
- **Expense Logging**: Record new expenses specifying who paid, the total amount, a description (optional) and how it is split (initially split equally among selected participants) --> basically "A spent 38€ on dinner. 18€ of those were f the benefit of B"
- **Balance & Settlement Calculation**: Automatically compute net balances (paid vs. owed) for each person and generate a clean debt-settlement breakdown (e.g., "Alice owes Bob 15.00€"). --> amounts as Double or calc as cents with Int
- **Persistence**: Save and load expense ledger to/from a JSON file and/or browser LocalStorage --> browser LocalStorage only once optional UI has been implemented/is WIP
- **Input Validation**: Robust validation preventing user errors (e.g., negative amounts, empty names, splitting with zero people etc.) with friendly error messages.
- **Expense Editing & Deletion**: Modify or remove previously recorded expenses.

## Can-have

- **Categories**: Tag expenses by category (e.g., Food, Transport, Accommodation) and view category-wise summaries --> tabs? diagrams? (Prio: middle)
- **Efficient Offset**: Suggesting the most efficient way to settle the owed amounts --> e.g. A ows 3€ to B and 4€ to C, B ows 3€ to C, C is good --> A pays 7€ to C to settle everything (Prio: high)
- **Web UI (`js-web` backend)**: An interactive browser-based user interface structured around an Elmish/DOM architecture (extending patterns from the course exercises) --> an UI is always more user-friendly because they are more self-explanatory, but I'm also happy with having moved this into "Can-have" :) (Prio: middle)
- **Multiple Currencies**: Record expenses in different currencies with manual exchange rate conversion. (Prio: low)

## Will-not-have

- **Backend Server / Cloud Sync**: Purely client-side application running locally.
- **Live API Integrations**: No automated fetching of live currency exchange rates over HTTP

## Effects and Handlers

- **`Ledger` Effect**: Manages trip state operations (adding participants, recording expenses, recalculating balances). 
  - *Primary Handler*: Maintains live ledger state and delegates persistence via the `Storage` effect.
  - *Testing Handler*: A pure in-memory handler used for deterministic unit tests of split math, balance calculations, and debt settlement.
- **`Storage` Effect**: Abstracts reading and writing serialized ledger data (`saveLedger`, `loadLedger`).
  - *File Handler*: Persists and loads JSON/text data on disk via Effekt's `io/filesystem`.
  - *Mock / In-Memory Handler*: Used in tests to verify save/load behavior and error handling without touching the filesystem.
- Can-have: **`FlashMsg` Effect**: Intercepts user warnings, validation failures, and success toasts.
  - *Handler*: Dispatches messages to be rendered in the UI header or console log for debugging.
--> honestly, I'll probably figure out along the way what exactly I need, but these are the basics I think

## FFI and Libraries

<!--
rule "Keep FFI surface minimal" applies:
  implement as much as possible in Effekt directly and keep FFI bindings small.
-->

### Must-have
- **Effekt Standard Library**: 
  - Utilizing `list`, `map`, `option`, and string manipulation modules.
  - `json` 
  - `Int`/`Double` with basic math (modulo, division etc)
  - `io/filesystem`
  - `io/error`
  - `io/console` for an interactive terminal mode (although I'll first go for singular commands and later move on to an interactive mode)
  - test-suite
--> honestly, I'll probably figure out along the way what exactly I need, but these are the basics

### Can-have
- **`js-web` backend DOM bindings**: 
  - Reusing and slightly expanding the FFI primitives built during coursework (`createElement`, `appendChild`, `innerHTML`, `onClick`, and basic input value getters).
  - `localStorage` (I'll figure out specifics when the time comes)
- **Browser Interop FFI**: A tiny FFI wrapper for browser LocalStorage (`localStorage.getItem` / `setItem`) or file download triggers for data export/import.