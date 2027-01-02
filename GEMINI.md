# STRICT WORKSPACE RULES (NOKIA 1.3 TA-1207 32-BIT PORT)
- TARGET HARDWARE: Nokia 1.3 (TA-1207), Qualcomm QM215 / Snapdragon 215 (4x ARM Cortex-A53 @ 1.3 GHz, 32-bit rmeabi-v7a, NEON VFPv4, 64-byte cache lines), Adreno 308 GPU (OpenGL ES 3.0), 1 GB LPDDR3 shared RAM, Android 10 Go (API 29).
- TOKEN & API QUOTA SAFETY (CRITICAL):
  1. NEVER scan directories, glob **/*, or read full large files (>100 lines).
  2. Read ONLY the exact file paths and line ranges specified by the user.
  3. Maximum 2 to 3 tool calls per turn. Apply edits directly without asking for confirmation or writing long explanations.
  4. Do NOT touch .github/workflows/nokia-apk.yml or uild_android/build.gradle unless explicitly instructed.
