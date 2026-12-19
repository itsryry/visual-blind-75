# 271. Encode and Decode Strings

**Difficulty:** Medium · **Pattern:** Arrays & Hashing · **LeetCode:** 271

> Step through this solution one move at a time: **[Encode and Decode Strings, visual walkthrough](https://tweakcode.app/solutions/encode-and-decode-strings)**

## The problem in plain words

Design `encode`, which turns a list of strings into one string, and `decode`, which turns that string back into the exact original list. The strings can contain any characters, including whatever you'd like to use as a separator, and can be empty.

TweakCode's editor checks both at once with `roundTrip(strs)`, which must return `decode(encode(strs))`. `["hi", "3#a", ""]` must come back unchanged.

## The key idea

Joining with a separator fails as soon as a string contains the separator: `"a,b"` and `["a", "b"]` would encode the same way. Escaping works but is fiddly.

Length-prefixing avoids the problem entirely. Write each string as its length, a `#`, then the string itself. The decoder reads digits up to the first `#`, then takes exactly that many characters, whatever they are, so a `#` inside a string is never mistaken for a marker.

## Solution: Length-Prefixed Encoding

1. `encode`: join `f"{len(s)}#{s}"` for every string.
2. `decode`: while `i` is in range, find `j`, the next `#`; read `size = int(encoded[i:j])`; take `encoded[j + 1 : j + 1 + size]`; set `i = j + 1 + size`.

```python
class Solution:
    def encode(self, strs: List[str]) -> str:
        return "".join(f"{len(s)}#{s}" for s in strs)

    def decode(self, encoded: str) -> List[str]:
        decoded, i = [], 0
        while i < len(encoded):
            j = encoded.index("#", i)
            size = int(encoded[i:j])
            decoded.append(encoded[j + 1:j + 1 + size])
            i = j + 1 + size
        return decoded

    def roundTrip(self, strs: List[str]) -> List[str]:
        return self.decode(self.encode(strs))
```

**Time:** O(n) · **Space:** O(n)

## Common mistakes

- **Splitting on the separator** `encoded.split("#")` breaks on any `#` inside a string. With length prefixes, always slice by length after the first `#` from the current position.
- **Losing empty strings** `["", ""]` encodes to `"0#0#"` and must decode to two empty strings. Splitting and filtering out empties would drop them.
- **Single-digit lengths** Reading one character as the length fails for strings of 10 or more characters. Read all digits up to the `#`.

## How to recognize this pattern

- Serialize a list of arbitrary strings, messages or fields into one string and back.
- Any time the payload could contain your delimiter, prefer a length prefix over escaping.
- The same idea is how many network protocols frame messages.

## Go further

The [full guide on TweakCode](https://tweakcode.app/solutions/encode-and-decode-strings) has the slower approaches too (Escape the Separator), the code in Python, JavaScript, Java and C++, and a step-by-step visual walkthrough you can play forwards and backwards.
