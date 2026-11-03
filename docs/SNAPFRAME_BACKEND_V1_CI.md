# SnapFrameBackendV1 CI integration (Winlator)

This branch contains a CI gate that fetches the pinned portable SnapFrame core, runs its host unit tests and cross-compiles the Android arm64 static library. It does not yet inject the Skyrim-specific DXVK hooks into this Winlator fork. A real Winlator backend requires selecting the runtime's exact DXVK revision and porting the host callback/present hooks; do not use the Skyrim adapter binary against an unrelated DXVK fork.
