# Vanity Address

Grind Bitcoin legacy addresses with a chosen prefix, with the expected cost printed before you start. Expected tries are computed exactly from the address value range before grinding starts.

Standard library only. Offline. No dependencies.

## Install

```bash
pip install git+https://github.com/deyman12/vanity-address.git
```

## Usage

```bash
vanity-address Lab
vanity-address BTC
```

## Notes

- Keys are generated locally with a CSPRNG and never leave the machine. Never use a vanity service that generates keys for you: whoever grinds the key can keep a copy.
- Stepping the key by one from a random start runs at tens of thousands of tries per second: 3 characters takes seconds, 4 takes minutes, and some prefixes can never occur in the legacy value range, which the tool detects up front instead of grinding forever.

## License

MIT
