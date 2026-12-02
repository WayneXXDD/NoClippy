# NoClippy compatibility build

Version 0.5.0.25 corrects the native hook declaration reported by Dalamud API 15. Original source: https://github.com/UnknownX7/NoClippy

The original plugin identity, configuration source and command handlers are retained. The changes are dated in the affected source files. Original authors and license notices remain in place. Complete corresponding source, including the pinned dependency used by the build, is published as source.zip next to the package.

GitHub Actions verifies the compiled hook signatures against the SDK's generated native delegates, preserves the configuration source, and publishes the stable package only after checks pass. Automated checks are not an in-game test.

