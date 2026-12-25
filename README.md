# fritzanity.github.io

Static GitHub Pages site. `health/` holds the public privacy policy and terms
for the owner's private Oura app (Lanman Health). It also hosts the Tesla Fleet
API third-party public key at:

`/.well-known/appspecific/com.tesla.3p.public-key.pem`

The file contains only a public key. The matching private key lives in the
macOS Keychain and is never committed. `.nojekyll` is required so Pages
serves the dot-directory.
