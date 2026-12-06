# kmpy-charset-normalizer

Kotlin Multiplatform transliteration scaffold for [charset-normalizer `v3.5.3`][upstream].

- **Upstream archive**: `charset_normalizer-3.5.3.tar.gz`
- **SHA-256**: `a250888753faa289e2997962fbb17c4960cbdb58575533ca6fceee68c224bdff`
- **License**: `MIT`
- **Kotlin namespace**: `io.github.kotlinmania.charsetnormalizer`
- **Package source root**: `tmp/charset_normalizer-3.5.3/src/charset_normalizer/` (12 package `.py` modules)
- **Upstream source inventory (excl. tests/docs)**: 18 `.py`, 4 `.pyx`/`.pxd`
- **Sibling `kmpy-*` dependencies**: none (zero-dependency leaf)

## Transliteration & Verification

```sh
./scripts/regenerate-python.sh
./scripts/regenerate-python.sh --check
./gradlew test
./gradlew build
```

[upstream]: https://pypi.org/project/charset-normalizer/
