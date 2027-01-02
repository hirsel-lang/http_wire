# HTTP Wire

`hirsel.ai/http_wire` provides low-level HTTP wire coding primitives with no
external dependencies beyond `std@1` and zero ambient authority (`authority: []`).

Add the package with `hirsel add github:hirsel-lang/http_wire`.

## Modules

- **`field_coding`** — RFC 7541 §5.1 N-bit prefixed integers (`read_prefixed`,
  `write_prefixed`) and RFC 7541 §5.2 / Appendix B canonical Huffman coding
  (`huffman_len`, `huffman_encode`, `huffman_decode`), shared by HPACK and
  QPACK (RFC 9204 §4.1.1, §4.1.2). Returns typed `CodingError` (`Malformed | TooLong`)
  on overflow, embedded EOS, invalid padding, or output limit overrun.
- **`field_index`** — Hash-chained dynamic table index (`empty`, `sized`,
  `index_charge`, `room`, `file`, `named`, `matching`, `candidate`, `hash`) for
  HPACK and QPACK encoders whose entries evict oldest-first.
- **`priority`** — RFC 9218 Extensible Prioritization Scheme parser and
  formatter (`default`, `priority`, `parse`, `parse_onto`, `format`,
  `field_value`, `DEFAULT_URGENCY`, `MAX_URGENCY`, `URGENCY_LEVELS`) over
  RFC 8941 / RFC 9651 Structured Fields dictionaries.

## Example

```hirsel
// Prefixed integers (RFC 7541 §5.1)
let mut wire: Bytes = list.new()
field_coding.write_prefixed(1337, 5, 0xe0, mut wire)
let mut at = 0u64
let value = field_coding.read_prefixed(wire, mut at, list.len(wire), 5)?

// Huffman coding (RFC 7541 §5.2)
let mut coded: Bytes = list.new()
field_coding.huffman_encode(b"www.example.com", mut coded)
let mut plain: Bytes = list.new()
field_coding.huffman_decode(coded, 0, list.len(coded), 64, mut plain)?

// RFC 9218 Priority field
let p = priority.parse(b"u=1, i")
let mut header: Bytes = list.new()
priority.format(p, mut header)
```

## Verification

```sh
hirsel fmt --check .
hirsel check . --frozen
hirsel audit . --frozen
hirsel test . --all --frozen
```
