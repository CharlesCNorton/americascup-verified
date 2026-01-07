# americascup-verified

Formalizing America's Cup Protocol and Racing Rules of Sailing.

## Scope

- **RRS Rule 10**: Port/Starboard right-of-way
- **RRS Rule 11**: Windward/Leeward when overlapped
- **RRS Rule 12**: Clear astern/ahead
- **RRS Rule 18**: Mark-room at marks
- **RRS Rule 26**: Starting sequence (5-4-1-0)
- **RRS Rule 44**: Two-turns penalty (720°)
- **AC Protocol**: First to 7 wins, nationality requirements
- **AC75 Class Rule**: Hull dimensions, crew limits

## Status

| EXISTS | SKELETON | NONTRIVIAL | PROVEN | STABLE | EXERCISED |
|--------|----------|------------|--------|--------|-----------|
| ✅ | ✅ | ✅ | ✅ | ✅ | ❌ |

## Key Theorems

- `starboard_has_right_of_way`: Rule 10 port/starboard
- `port_must_keep_clear`: Rule 10 obligation
- `two_turns_is_720`: Rule 44 penalty rotation
- `start_sequence_length`: Four signals in sequence
- `seven_wins_determines_winner`: First to 7 wins match
- `all_nationals_satisfies`: Nationality requirement

## Build

```bash
coqc AmericasCup.v
```

## License

MIT

## Author

Charles C. Norton
