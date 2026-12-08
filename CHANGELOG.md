# Phonexia gRPC application interface

## 2.33.0 (2026-12-08)
### Added
- `ListSupportedFormats` RPC to `MediaProcessing` service in `phonexia.grpc.technologies.media_processing.v1`
  listing the input media formats and audio codecs supported by the microservice
### Changed
- Renamed the `BillingCounter` message to `Counter` and the `billing_counters` field of `LicensingInfoResult` to
  `counters` in the beta `phonexia.grpc.common.beta.Licensing` service

## 2.32.0 (2026-11-10)
### Added
- `ExtractStream` streaming RPC to `VoiceprintExtraction` service in
  `phonexia.grpc.technologies.speaker_identification.v1` for real-time voiceprint extraction, continuously returning
  updated voiceprints as audio is received
- Added `ExtractStreamRequest`, `ExtractStreamConfig`, `ExtractStreamResult` and `ExtractStreamResponse` messages
- `ExtractStreamConfig` supports `rolling_speech_length` (rolling window of speech used for extraction, enabling
  speaker change detection), `speech_update_interval` (amount of speech between emitted results) and
  `enable_vector_voiceprint`
### Changed
- Raised the minimum supported Python version from 3.9 to 3.11, dropping support for end-of-life versions
### Removed
- `TranscriptionNormalization` service in `phonexia.grpc.technologies.transcription_normalization.v1`

## 2.31.2 (2026-09-14)
### Removed
- `ReferentialDeepfakeDetection` service in `phonexia.grpc.technologies.referential_deepfake_detection.v1`

## 2.31.1 (2026-06-29)
### Fixed
- Minor documentation fixes

## 2.31.0 (2026-05-19)
### Added
- `phonexia.grpc.common.beta.Licensing` service with billing counters support for floating licenses
  - Added `billing_counters` field to `LicensingInfoResult` for counter-based billing information
  - Added `BillingCounter` and `CurrentPeriod` messages for detailed billing data
  - Added `valid_until_timestamp` field as replacement for deprecated `valid_until` field

## 2.30.0 (2026-04-14)
### Added
- `phonexia.grpc.technologies.media_processing.v1.MediaProcessing` service


## 2.29.0 (2026-03-03)
### Added
- `technology_name` field added to `phonexia.grpc.common.GetStatusResponse`


## 2.28.0 (2026-01-22)
### Added
- `phonexia.grpc.technologies.phoneme_recognition.v1.PhonemeRecognition` service
- `phonexia.grpc.technologies.grapheme_to_phoneme_conversion.v1.GraphemeToPhonemeConversion` service

## 2.27.1 (2025-12-17)
### Fixed
- `MatchedKeyword.PronunciationSource` in `phonexia.grpc.technologies.keyword_spotting.v1` may be `PARTLY_GENERATED` instead of `USER` if the keyword contains multiple words separated by the word separator

## 2.27.0 (2025-12-08)
### Added
- File `google/rpc/status.proto` and `google/rpc/error_details.proto` from [Google's repository](https://github.com/googleapis/googleapis/blob/master/google/rpc/error_details.proto) removing the requirement to have googleapis dependency
- Support for richer error model in `SpeechToText` service in `phonexia.grpc.technologies.speech_to_text.v1` (see [Error handling](https://docs.cloud.phonexia.com/products/speech-platform-4/microservices/guides/error-handling) for more details)

## 2.26.0 (2025-11-20)
### Added
- `DetectConfig` message with `speech_length` field in `phonexia.grpc.technologies.deepfake_detection.v1`
- `speech_length` field to `DetectResult` in `phonexia.grpc.technologies.deepfake_detection.v1`

## 2.25.0 (2025-10-20)
### Added
- `DetectConfig` message with `speech_length` field in `phonexia.grpc.technologies.referential_deepfake_detection.v1`

## 2.24.0 (2025-10-14)
### Added
- `ReferentialDeepfakeDetection` service in `phonexia.grpc.technologies.referential_deepfake_detection.v1`

## 2.23.0 (2025-10-09)
### Added
- `vector` message in `phonexia.grpc.common`
- `VoiceprintConversion` service in `phonexia.grpc.technologies.speaker_identification.v1`
- `enable_vector_voiceprint` field to `ExtractConfig` in `phonexia.grpc.technologies.speaker_identification.v1`
- `vector_voiceprint` field to `ExtractResult` in `phonexia.grpc.technologies.speaker_identification.v1`

## 2.22.0 (2025-10-06)
### Changed
- `DeepfakeDetection` service moved from `phonexia.grpc.technologies.deepfake_detection.experimental` to `phonexia.grpc.technologies.deepfake_detection.v1`

## 2.21.0 (2025-09-21)
### Added
- `VoiceprintMerging` service in `phonexia.grpc.technologies.speaker_identification.v1`

## 2.20.0 (2025-07-17)
### Added
- `AudioQualityEstimation` service in `phonexia.grpc.technologies.audio_quality_estimation.v1`
- `TimeAnalysis` service in `phonexia.grpc.technologies.time_analysis.v1`

## 2.19.0 (2025-07-02)
### Added
- `SpeechToText` service in `phonexia.grpc.technologies.speech_to_text.v1`

## 2.18.0 (2025-06-17)
### Added
- `ReplayAttackDetection` service in `phonexia.grpc.technologies.replay_attack_detection.experimental`

## 2.17.0 (2025-06-04)
### Added
- `AudioManipulationDetection` service in `phonexia.grpc.technologies.audio_manipulation_detection.experimental`

# 2.16.2 (2025-05-20)
### Updated
- Documentation for `phonexia.grpc.technologies.deepfake_detection.experimental.DetectResult.score` which is now LLR score

# 2.16.1 (2025-04-23)
### Fixed
- Downgraded `grpc` library to version 1.67.1 due to compatibility issues

# 2.16.0 (2025-04-10)
### Added
- `TranscriptionNormalization` service in `phonexia.grpc.technologies.transcription_normalization.v1`

## 2.15.1 (2025-04-08)
### Updated
- `grpc` library to version 1.69.0

## 2.15.0 (2025-04-07)
### Added
- Interface for `Status` in `phonexia.grpc.common`
- Field `license_flags` to `LicensingInfoResult` in `phonexia.grpc.common`

# 2.14.0 (2025-04-07)
### Added
- `AgeEstimation` service in `phonexia.grpc.technologies.age_estimation.v1`

# 2.13.0 (2025-04-01)
### Added
- `DiarizeResponse.speech_length` field in `phonexia.grpc.technologies.speaker_diarization.v1`

## 2.12.1 (2025-03-13)
### Fixed
- Moved `confidence_sharpness` field into `config` field in `phonexia.grpc.technologies.keyword_spotting.v1`

## 2.12.0 (2025-02-26)
### Added
- Interface for `KeywordSpotting` in `phonexia.grpc.technologies.keyword_spotting.v1`

## 2.11.0 (2025-01-22)
### Added
- Support for audio processing in `phonexia.grpc.technologies.gender_identification.v1`
### Changed
- `IdentifyResult.score_male` and `IdentifyResult.score_female` are optional in `phonexia.grpc.technologies.gender_identification.v1`
  (they are not set for empty/short audio or voiceprint created from empty/short audio)

## 2.10.0 (2025-01-20)
### Added
- `Word` message that represents detailed per-word segmentation of segment in `phonexia.grpc.technologies.enhanced_speech_to_text_built_on_whisper.v1`

## 2.9.0 (2025-01-08)
### Added
- Interface for `DeepfakeDetection` in `phonexia.grpc.technologies.deepfake_detection.experimental`

## 2.8.0 (2024-12-09)
### Added
- Interface for `Denoiser` in `phonexia.grpc.technologies.denoiser.v1`

## 2.7.0 (2024-10-23)
### Added
- `Extract` method for languageprint extraction in `phonexia.grpc.technologies.language_identification.v1.LanguageIdentification`
- Languageprint support in `Identify` method in `phonexia.grpc.technologies.language_identification.v1.LanguageIdentification`
- `Adapt` method for adaptation profile creation in `phonexia.grpc.technologies.language_identification.v1.LanguageIdentification`
- Support for using adaptation profile in `Identify` and `ListSupportedLanguages` in `phonexia.grpc.technologies.language_identification.v1.LanguageIdentification`

## 2.6.0 (2024-10-14)
### Added
- Interface for `Emotion Recognition` in `phonexia.grpc.technologies.emotion_recognition.v1`

## 2.5.0 (2024-09-16)
### Added
- `probability` field in `phonexia.grpc.technologies.gender_identification.v1.Score`

## 2.4.0 (2024-09-11)
### Added
- Interface for `Voice Activity Detection` in `phonexia.grpc.technologies.voice_activity_detection.v1`

## 2.3.1 (2024-08-20)
### Changed
- `max_speakers` argument is made optional in `phonexia.grpc.technologies.speaker_diarization.v1.DiarizeConfig` message

## 2.3.0 (2024-07-09)
### Changed
- `score` field to `probability` in `phonexia.grpc.technologies.language_identification.v1.LanguageIdentificationScore`
- `individual_languages` field to `languages` in `phonexia.grpc.technologies.language_identification.v1.LanguageIdentificationScore`
### Added
- `IdentifierType` enum and `identifier_type` field in `phonexia.grpc.technologies.language_identification.v1.LanguageIdentificationScore`
- Support for raw audio streaming using the `raw_audio_config` field in `phonexia.grpc.common.Audio`

## 2.2.0 (2024-06-19)
### Added
- `individual_languages` field in `phonexia.grpc.technologies.language_identification.v1.LanguageIdentificationScore` for languages belonging to a group

## 2.1.0 (2024-05-30)
### Added
- Interface for `language identification` in `phonexia.grpc.technologies.language_identification.v1`

## 2.0.0 (2024-04-25)
### Changed
- Renamed `speech_to_text_whisper_enhanced` to `enhanced_speech_to_text_built_on_whisper`
### Added
- `SpeechToText.Translate` rpc for machine translation
- `SpeechToText.ListSupportedLanguages` now also lists languages for translation

## 1.5.0 (2024-03-27)
### Added
- Interface for `gender identification` in `phonexia.grpc.technologies.gender_identification.v1`

## 1.4.0 (2024-02-29)
### Added
- `ExtractConfig.speech_length` parameter in `phonexia.grpc.technologies.speaker_identification.v1` to specify the maximum speech length from which the voiceprint will be extracted.

## 1.3.0 (2024-02-22)
### Added
- Interface for `speaker diarization` in `phonexia.grpc.technologies.speaker_diarization.v1`

## 1.2.0 (2024-02-19)
### Added
- `Audio.time_range` parameter in `phonexia.grpc.common` to specify `start`/`end` times from/to which to process the audio
- `TranscribeConfig.enable_language_switching` parameter in `phonexia.grpc.technologies.speech_to_text_whisper_enhanced.v1` to turn on automatic language switching approximately every 30 seconds

## 1.1.0 (2024-01-17)
### Added
- Interface for `speech to text whisper enhanced` in `phonexia.grpc.technologies.speech_to_text_whisper_enhanced.v1`

## 1.0.0 (2023-12-12)
### Added
- Common interface for microservices in `phonexia.grpc.common`
- Interface for `licensing` in `phonexia.grpc.common`
- Interface for `health_check` in `phonexia.grpc.common`
- Interface for `voiceprint extraction` and `comparison` in `phonexia.grpc.technologies.speaker_identification.v1`
