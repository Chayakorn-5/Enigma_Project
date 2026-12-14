# Enigma Simulator (Phase 1)

A simplified three-rotor Enigma I simulator written in Python using four cooperating classes: `Plugboard`, `Rotor`, `Reflector`, and `EnigmaMachine`.

## Requirements

- Python 3.10 or newer
- Standard library only (no packages to install)

## Files

- `enigma.py`: the simulator and a command-line interface
- `test_enigma.py`: unit tests

## How to run

Interactive program:

```
python enigma.py
```

You will be asked for starting windows (default `AAA`), optional plugboard pairs (e.g. `AB CD`), and a message. The program prints the output and the final rotor windows.

Example session:

```
$ python enigma.py
Starting windows [AAA]: AAA
Plugboard pairs (e.g. AB CD):
Message: HELLOWORLD
Output: ILBDAAMTAZ
Final windows: AAK
```

Use it from Python:

```python
from enigma import make_machine

settings = dict(positions="MCK", pairs=("AB", "CD", "EF"))
cipher = make_machine(**settings).process_text("ATTACK")
plain = make_machine(**settings).process_text(cipher)   # fresh machine to decrypt
```

To decrypt, always create a **fresh** machine with the same starting configuration. Reusing a machine that has already stepped gives the wrong result.

## Running the tests

```
python -m doctest -v enigma.py
python -m unittest -v test_enigma.py
```

The tests cover the reference vectors (`AAAAA -> BDZGO`, `HELLOWORLD -> ILBDAAMTAZ`), the encryption/decryption round trip with a fresh machine, invalid plugboard pairs, rotor-position validation, forward/backward inversion, double-stepping (`ADU -> ADV -> AEW -> BFX`), nonletter handling, the reflector, and atomic `set_positions`.

## Design

| Class | Responsibility |
|---|---|
| `Plugboard` | Symmetric letter swaps; validates pairs (distinct, unused, at most 10) |
| `Rotor` | Fixed wiring and inverse, window position, notch, `advance()`, `forward()`/`backward()` |
| `Reflector` | Fixed reciprocal pairing, no letter maps to itself |
| `EnigmaMachine` | Owns the rotors, reflector and plugboard; decides stepping order (including double-step) and the signal path |

Signal path for one letter: step rotors, then plugboard -> right -> middle -> left -> reflector -> left -> middle -> right -> plugboard.

## Limitations

- Ring settings (Ringstellung) are fixed at A and cannot be changed.
- Only rotors I, II, III and reflector B are included (no rotors IV/V, no other reflectors).
- The input is uppercased; spaces, digits and punctuation are discarded and do not step the rotors. This is a deliberate educational convention and not the historical message procedure.
- The full historical procedure (message keys, indicator setting, operator rules) is not implemented.
- The program is a teaching simulation and must not be used for real security.