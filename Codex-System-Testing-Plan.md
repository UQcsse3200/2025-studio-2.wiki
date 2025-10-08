# Codex System Testing Plan

## Goal

The goal is to ensure the correct functionality of the Codex System in it's entirety, which requires writing three unit tests for each of the main important classes it relies on:
- `CodexService`, which acts as a global service that maintains and manages the state of codex entries in the game.
- `CodexTerminalFactory`, a factory that returns an instance of a codex terminal entity, and holds a reference to the entry it should unlock.
- `CodexTerminalComponent`, a component that should be attached to codex terminal entities. It enables interaction with the terminal, allowing for certain properties about the terminal to be changed afterwards. It also unlocks the entry the terminal holds for the player.

## `CodexService`

### Setup

#### Dependencies:

#### Before Each Test:

### Test Cases

## `CodexTerminalFactory`

### Setup

#### Dependencies:

#### Before Each Test:

### Test Cases

## `CodexTerminalComponent`

### Setup

#### Dependencies:

#### Before Each Test:

### Test Cases