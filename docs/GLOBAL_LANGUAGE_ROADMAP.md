# AtmaBodh global language roadmap

## First phase: language selector and locale foundation

The app now offers 25 selectable language codes (Hindi and English plus 23 additional languages) with native-script names, remembers the selection on the device, and switches document direction for Arabic and Urdu.

## Translation integrity

- Hindi and English are the currently available complete content packs. Bengali, Marathi, Tamil, Telugu and Gujarati have starter translations for 19 shared interface labels only; the rest of each screen and all study content still use English fallback.
- Other languages are explicitly marked as fallback until reviewed translations are shipped. Five Indian languages are marked partial-ui, not fully available.
- For those languages, study content currently falls back to English and a visible notice explains this.
- Never label machine-generated or partial text as a complete translation.

## Language rollout

1. Translate and review the common navigation and core study interface.
2. Translate content libraries in topic-sized packs, preserving source names and citations.
3. Have fluent reviewers validate terminology, scripture names, transliteration and RTL layout.
4. Mark a locale as available only after its interface and agreed content scope pass review.

## Infrastructure

Keep translation files versioned in this repository initially. Any future translation-management or inference service must be hosted on Shivasha-owned infrastructure and use Shivasha identity and Shivasha SQL; do not introduce paid third-party translation APIs or external cloud dependencies without explicit approval.
