# Pedalboard2 JUCE 8 initial migration

Experimental Windows x64 build candidate, not compiled or runtime tested. Overlay on original Pedalboard2 repository. Original GPL notices remain in source. Pedalboard3 by Project12x was consulted for JUCE 8 API migration, notably transport PositionInfo. No new rack, keyboard or NAM code imported.

Copy your existing licensed VST2 SDK headers aeffect.h, aeffectx.h, vstfxstore.h into external/VST2_SDK/pluginterfaces/vst2.x/ before building. The headers are not distributed here. GitHub Actions needs access to those headers; do not publish them without permission. CMake fetches JUCE 8.0.12. The legacy Jucer build is not used. Windows is the initial target; old unused custom plugin formats and JACK are excluded from CMake. Settings are isolated from installed Pedalboard2. Existing PDL format remains unchanged. First CI build may reveal additional obsolete APIs. Test audio with muted monitoring first.
