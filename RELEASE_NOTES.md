# boom 1.0.0

Image popups for Blueprint compile failures and runtime exceptions in the Unreal Editor.

- Custom PNG image and popup size.
- Personal editor preferences.
- Cooldown protection, one popup window, and automatic dismissal.
- Tools-menu preview and `boom.Preview` console command.

**Compatibility:** Epic Launcher Unreal Engine 5.6.1, Windows x64, editor only. This is a precompiled download without C++ implementation source or debug symbols. It cannot be rebuilt for another engine version. Projects requesting module recompilation require the source edition.

Install by extracting the archive and copying `boom` into `YourProject/Plugins`. See the repository README for setup instructions.

BuildPlugin strict compilation and the exception-filter automation test passed. A real Blueprint null-reference exception triggered the popup and was visually verified. Fab approval is not implied.

## SHA256

boom-1.0.0-UE56-Win64.zip

BA41A6B3640779D5AE69361962BAF3A108A912848AB703DE85489C25107D74F3
