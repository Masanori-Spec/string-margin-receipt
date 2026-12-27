# StringMarginReceipt

[配布ZIPをダウンロード](./StringMarginReceipt-v1.0.zip)。GitHubの「Code → Download ZIP」ではなく、この配布ZIPを使ってください。


Offline receipt for **Java String margin and line-normalization changes**. A trailing line terminator can prevent stripIndent from removing common leading margin, while trailing whitespace is still removed. indent(0) can add a final LF; negative indent treats a tab as one whitespace character, not a visual tab stop. String.trim and strip use different whitespace definitions. CR/LF/CRLF are String.lines delimiters; Unicode line/paragraph separators and NEL are not.

StringMarginReceipt compares bounded synthetic raw UTF-16 fixtures before and after explicit operation changes and returns minimum permitted modifications preserving selected observations. It is not a Java text-block compiler, file editor, general Unicode normalization engine or visual layout tool.

Japanese: README.ja.md（配布ZIP内: README.ja.md） · Evidence: VALIDATION.md（配布ZIP内: VALIDATION.md） · MIT: [LICENSE](LICENSE)

## Run offline

Python 3.10+ standard library, OpenJDK **21.0.13.1** source-file mode. Verified Linux / Python 3.12.16. POSIX pipe selection used; other JVM/OS builds not certified. No downloads, packages, accounts, network, arbitrary source code or real user text. Existing outputs are never overwritten.

    python3 string_margin.py plan examples/01-terminal-optout.json --out receipt.json --export result
    python3 string_margin.py check examples/01-terminal-optout.json receipt.json
    python3 result/replay.py result/recipe.json --out-dir result-again

Main example: a two-line string has common leading indentation, trailing spaces and a final CRLF. stripIndent preserves the leading margin because of the final terminator, strips trailing whitespace, and normalizes terminators to LF. The candidate indent(-2) instead removes leading whitespace and keeps trailing spaces. Restoring stripIndent is the one-site minimum authorized change. Exported replay.py and MarginProbe.java are exact copies of the shipped source, independent of planner. **Main.final is raw UTF-16BE bytes without BOM**, including any unpaired surrogate code units (not necessarily valid standalone Unicode text). Main.evidence.json and trace.json are ASCII JSON containing raw hex and observations. See walkthrough/ and examples/index.json.

## Contract

    {
      "version":1,
      "steps":[{
        "old":{"op":"stripIndent","arg":"-"},
        "choices":[{"op":"indent","arg":-2},{"op":"stripIndent","arg":"-"}]
      }],
      "fixtures":{"Main":{"text_hex":"00200020004100200020000d000a0020002000200020004200200020000d000a","probes":["0020","000a"]}},
      "views":[{"id":"keep","fixture":"Main","stage":1,"metric":"output_hex","target":"old"}]
    }

- 1–24 sequential transformation sites, each with 1–5 distinct choices, candidate first. Old need not be selectable.
- 1–6 fixtures. text_hex is lower-case raw UTF16BE hex, exactly four digits per 16-bit code unit; zero to 128 units, maximum 32 String.lines lines. NUL, surrogate halves/pairs and other nonprinting units are represented literally as code units. No decoder replacement or normalization. 0–16 distinct probes, each one to eight lowercase hex bytes.
- Stage 0 initial raw string; each successive stage is after one fixed transformation. The finite domain and bounded positive indent constrain output to at most 6400 UTF16 units. JSON input/receipt max 6 MB.
- 1–60 uniquely named views, fixture, stage, metric, target old/candidate/soft. At least one hard observation; old/candidate binds exact respective baseline, soft can change.

### Fixed operations

Policy op and arg:

- identity: leave the String unchanged.
- trim: actual String.trim; removes leading/trailing code units with values <= U+0020 (including NUL).
- strip / stripLeading / stripTrailing: actual String methods using Java whitespace, not Python whitespace, and excluding NBSP U+00A0, figure space U+2007 and narrow NBSP U+202F.
- stripIndent: actual String.stripIndent; compute minimum leading whitespace across nonblank lines and the logical final line even if blank; remove incidental common margin, trailing whitespace, empty out whitespace-only lines and normalize terminators. A string ending with CR or LF has logical final empty line, so leading margin minimum is zero. This runtime method does not compile Java text blocks.
- indent: actual String.indent(n), arg integer -32..8 or Integer.MIN_VALUE. Positive inserts U+0020 per line, negative removes at most that many leading Java whitespace characters, MIN_VALUE removes all leading whitespace per line. Nonempty input line sequences get normalized LF termination, including final LF; empty input yields empty. Tab is one character, no visual column calculation.
- All non-indent operations use arg "-".

### Projections

state (whole row), output_hex (raw resulting UTF16BE), size (bytes), unit_count (16-bit code units), codepoint_count (Java codePointCount including pairs combined, unpaired counted individually), blank (String.isBlank), empty, lines_hex (actual String.lines), terminators (aligned CR/LF/CRLF hex or null for unterminated line), terminal (ends CR/LF), line_count (String.lines count, no extra empty tail after terminal terminator), blank_lines (zero-based indices), line_indents, line_trailing, leading_ws, trailing_ws (removed code-unit counts via Java stripLeading/Trailing), whitespace_positions (Character.isWhitespace(char) per unit), space_positions (Character.isSpaceChar(char) per unit), counts/count (non-overlapping raw byte probes, may cross unit boundaries), status, diagnostic. The count view requires a probe from fixture. All positions and byte evidence are exact for the pinned runtime; Unicode supplementary pair behavior is tested on bounded fixtures, no claims of arbitrary Unicode processing. A blank final line with no terminator may disappear as content while its preceding newline remains; line terminator count can be preserved even if terminal status/line_count change.

## Minimum proof

The planner minimizes changed sites from candidate, then number of changed declared observations relative to candidate (including soft), then lexicographic choice indices. It evaluates the entire first feasible edit depth before returning a minimum in the finite allowed choices. Cap counts candidate combinations (default 10000). Required fixture/stage output and observations must agree with actual Java and production model; disagreement at the proof depth yields HOLD even after finding a feasible choice. An independent regex-line and Unicode category oracle tests both models. Check recomputes the entire receipt. Exit 0 match/repair, 3 HOLD (runtime unsupported, disagreement, cap or infeasible), 2 malformed/out-of-domain input, receipt mismatch or I/O. No export or selected policy on HOLD.

Scope excludes actual application source or text, arbitrary encodings or locale behavior, Java text-block lexing/escape processing, arbitrary regexes, Unicode grapheme shaping, visual tab stops, file rewriting, performance testing, non-BMP exhaustive code point classification (all individual BMP code units are tested), alternate JVM versions and universal program equivalence. The synthetic raw units include unpaired surrogates; do not treat .final as valid UTF-8 or automatically replace invalid UTF16 sequences.

## Primary sources

- [Java SE21 String](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/lang/String.html): trim, strip, stripLeading, stripTrailing, isBlank, lines, indent, stripIndent.
- [Java SE21 Character](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/lang/Character.html): isWhitespace and isSpaceChar; UTF16 representation.

The Java APIs already supply transformations. This tool adds explicit finite preservation search, minimum-site receipt and real native evidence. IndentDelta concerns EditorConfig precedence, SpaceTether XML literal whitespace, FieldRebuildReceipt AWK record reconstruction, Utf16EditReceipt StringBuilder editing; StringMarginReceipt is runtime String margin, whitespace-definition and CR/LF normalization focused.
