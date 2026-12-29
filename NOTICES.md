# Third-party notices

The original Hirsel source in `hirsel.ai/http_wire` is licensed under the MIT license.

## IETF RFC 7541 (HPACK Huffman coding tables)

- **Upstream:** https://www.rfc-editor.org/rfc/rfc7541.txt (May 2015, Appendix B; and test-only Appendix B/C vectors in `laws/huffman_laws.hirsel` and `laws/priority_laws.hirsel`)
- **Revision:** RFC 7541 (May 2015)
- **Files:** `field_coding.hirsel` (and test-only `laws/huffman_laws.hirsel`, `laws/priority_laws.hirsel`)
- **Status:** Changed — Appendix B Huffman code table transcribed and adapted into Hirsel data tables.
- **License:** Revised BSD License (IETF Trust Legal Provisions, https://trustee.ietf.org/documents/trust-legal-provisions/tlp-5/)

```text
Copyright (c) 2015 IETF Trust and the persons identified as authors of the code. All
rights reserved.

Redistribution and use in source and binary forms, with or without modification, are
permitted provided that the following conditions are met:

Redistributions of source code must retain the above copyright notice, this list of
conditions and the following disclaimer.

Redistributions in binary form must reproduce the above copyright notice, this list
of conditions and the following disclaimer in the documentation and/or other
materials provided with the distribution.

Neither the name of Internet Society, IETF or IETF Trust, nor the names of specific
contributors, may be used to endorse or promote products derived from this software
without specific prior written permission.

THIS SOFTWARE IS PROVIDED BY THE COPYRIGHT HOLDERS AND CONTRIBUTORS “AS IS” AND ANY
EXPRESS OR IMPLIED WARRANTIES, INCLUDING, BUT NOT LIMITED TO, THE IMPLIED
WARRANTIES OF MERCHANTABILITY AND FITNESS FOR A PARTICULAR PURPOSE ARE DISCLAIMED.
IN NO EVENT SHALL THE COPYRIGHT OWNER OR CONTRIBUTORS BE LIABLE FOR ANY DIRECT,
INDIRECT, INCIDENTAL, SPECIAL, EXEMPLARY, OR CONSEQUENTIAL DAMAGES (INCLUDING, BUT
NOT LIMITED TO, PROCUREMENT OF SUBSTITUTE GOODS OR SERVICES; LOSS OF USE, DATA, OR
PROFITS; OR BUSINESS INTERRUPTION) HOWEVER CAUSED AND ON ANY THEORY OF LIABILITY,
WHETHER IN CONTRACT, STRICT LIABILITY, OR TORT (INCLUDING NEGLIGENCE OR OTHERWISE)
ARISING IN ANY WAY OUT OF THE USE OF THIS SOFTWARE, EVEN IF ADVISED OF THE
POSSIBILITY OF SUCH DAMAGE.
```

## Test-only fixtures (outside published package)

- `laws/sf_dictionary_rows.hirsel` restates dictionary rows and wrapped item/inner-list test rows from https://github.com/httpwg/structured-field-tests at `d2631437ac370a3a231be9f1d71aa8bfbf91a007`, Copyright (c) 2018- IETF Trust and the persons identified as authors of the code, Revised BSD License; see `laws/LICENSE-structured-field-tests`.
