# Homebrew tap for Rust Motion

```bash
brew tap rust-motion/tap
brew install rust-motion
```

This installs the prebuilt `rust-motion` CLI from the
[Rust Motion releases](https://github.com/rust-motion/rust-motion/releases) for macOS (Apple
silicon and Intel) and Linux (x86-64). Render a first video with:

```bash
rust-motion render --composition HelloWorld --output video.mp4
```

`Formula/rust-motion.rb` is a copy of
[`packaging/homebrew/rust-motion.rb`](https://github.com/rust-motion/rust-motion/blob/main/packaging/homebrew/rust-motion.rb).
Update it there first for each release, then copy it here. CI installs and tests the formula on
macOS and Linux.
