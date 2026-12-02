# Pillgrim Accessibility Statement

Updated December 1, 2026.

Pillgrim aims to meet WCAG 2.2 AA and supports these iOS and iPadOS features across its common tasks: onboarding, playing a round, practice, the island and garden, focus sessions, mock exams, widgets and settings.

- **VoiceOver.** Every control has a label, quest tiles and progress rings read as one element with their value, the week reads as a sentence, and the concentration simulator speaks its peak, trough and whether it sits in the therapeutic window. Every island region is a labelled button, so the map works as a list.
- **Voice Control.** Every action is a standard button, toggle or slider with a visible name.
- **Larger Text.** All text uses Dynamic Type. At accessibility sizes, quest tiles and tables reflow into stacked layouts rather than truncating.
- **Dark Interface.** Every colour has a designed dark value.
- **Differentiate Without Colour Alone.** Mastery is shown by plant stage, fill and a written label. Right and wrong answers use symbols and words.
- **Sufficient Contrast.** Every text and control colour pairing is checked by automated tests in light, dark and both increased-contrast appearances, and the increased-contrast colours are tested to be stronger.
- **Reduced Motion.** All animation goes through one helper that replaces movement with a short crossfade. Calm mode in Settings turns off sounds, haptics, moving scenery and surprise animations together.
- **Captions and Audio Descriptions.** Not applicable: Pillgrim has no video and its optional sea sound carries no speech.

Automated checks run on every change. Before each release the common tasks are completed with VoiceOver, Voice Control and the largest text size on an iPhone and an iPad.
