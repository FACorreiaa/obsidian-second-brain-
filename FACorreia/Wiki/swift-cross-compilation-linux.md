# Swift: Cross-Compilation to Linux

## Definition
A workflow for compiling Swift code on a Mac using the Swift Static Linux SDK and deploying tiny static binaries to lightweight Linux containers — avoiding server-side compilation overhead and enabling Docker-free container deployments via Apple's Container CLI.

## Sources
- raw/Swift/Cross compilation Swift Software.md

## Benefits over direct Docker builds
- Build on powerful Mac (no server CPU/RAM drain during compile)
- Static binaries = tiny images (no full Swift runtime, smaller attack surface)
- No compiler/tools on production server = faster, cheaper, more secure deploys
- Avoids heavy multi-stage Docker images that rebuild server-side

## How-to
```bash
# 1. Install Swift Static Linux SDK (via swiftly or swift.org)

# 2. Build
swift build --swift-sdk linux -c release

# 3. Package with Apple's Container CLI (new in 2025, Docker-free)
container build --arch amd64 .
```

**Full guide:** swift.org/documentation/server/guides/packaging.html  
**Apple's Containerization repo:** github.com/apple/containerization

## Backlinks
- [[swift-wasm]]
- [[ios-app-ai-second-brain]]
- [[cross-compilation-swift-software]]
