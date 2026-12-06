# Changelog

# nanogram - 2026-12-06 - 7f5bf74
Source: dkaraush/jlatexmath-android `android` @ 7f5bf74 (fast-forward from 919e50b).
* Parser: a crafted formula that nests macros which parse an argument more than once (such as `\sideset`) can no longer hang rendering. Each top-level formula gets a parse work budget, and parsing stops with a `ParseException` once it is spent (7f5bf74).
* Parser: the nesting depth limit is kept per thread, so formulas rendered on several threads at once no longer share one counter (7f5bf74).

# 0.2.0
* Deprecate `fitCanvas` (always rely on supplied bounds)

# 0.1.2
* Fix `JavaFontRenderingBox` (render arbitrary text)

# 0.1.1
* `JLatexMathDrawable.icon` getter
* migrate to `androidx.annotation`