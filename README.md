# Apple AI Research & Demo Applications

This repository contains a collection of Apple AI demo applications and documentation exploring various Apple frameworks, including Foundation Models, Vision Framework, and Speech-to-Text capabilities.

## 📁 Repository Structure

### Demo Applications

Located in `Apple/AI/demoApps/`:

#### 1. **Adding Intelligent App Features with Generative Models**
- **Path**: `AddingIntelligentAppFeaturesWithGenerativeModels/`
- Trip planning application using Foundation Models
- Demonstrates intelligent content generation for travel itineraries
- Built with SwiftUI and Foundation Models framework

#### 2. **Advanced Speech-to-Text Capabilities**
- **Path**: `BringingAdvancedSpeechToTextCapabilitiesToYourApp/`
- Sample app showcasing advanced speech recognition
- Real-time audio recording and transcription
- Uses Speech Analyzer framework

#### 3. **Dynamic Game Content Generation**
- **Path**: `GenerateDynamicGameContentWithGuidedGenerationAndTools/`
- Coffee shop game with AI-generated content
- Demonstrates guided generation and tool calling
- Features dynamic dialog and encounter generation

#### 4. **Document Table Recognition**
- **Path**: `RecognizingTablesWithinADocument/`
- Document scanning and table extraction
- Uses Vision Framework's new `RecognizeDocumentsRequest` API
- Camera integration for real-time document capture

### Documentation

Located in `Apple/AI/Docs/FoundationModels/`:

- **Bring_advanced_speech-to-text_to_your_app_with_Speech_Analyzer.md** - Guide on implementing Speech Analyzer
- **Deep_dive_into_Foundation_Models_Framework.md** - In-depth exploration of Foundation Models
- **Discover_machine_learning_and_AI_frameworks_on_Apple_plaforms.md** - Overview of Apple ML/AI frameworks
- **Explore_prompt_design_and_Safety_for_foundation_models.md** - Best practices for prompts and safety
- **Meet_the_Foundation_Models_framework.md** - Introduction to Foundation Models
- **Read_docs_using_the_vision_framework.md** - Vision Framework document reading capabilities

## 🚀 Getting Started

### Requirements

- macOS 15.0 or later
- Xcode 16.0 or later
- iOS 18.0+ (for iOS apps)
- Swift 6.0+

### Running Demo Applications

Each demo application is self-contained with its own Xcode project:

```bash
# Example: Open the Trip Planner app
cd Apple/AI/demoApps/AddingIntelligentAppFeaturesWithGenerativeModels
open FoundationModelsTripPlanner/FoundationModelsTripPlanner.xcodeproj
```

### Project Configuration

Each project includes a `Configuration/SampleCode.xcconfig` file for build settings.

## 📚 Key Technologies

- **Foundation Models Framework** - Apple's on-device generative AI capabilities
- **Vision Framework** - Document recognition, table extraction, and computer vision
- **Speech Framework** - Advanced speech-to-text with Speech Analyzer
- **SwiftUI** - Modern declarative UI framework
- **Swift Concurrency** - Async/await for modern concurrent code

## 🔍 Notable Features

### Vision Framework (Document Recognition)
The `RecognizingTablesWithinADocument` app demonstrates:
- Automatic table structure detection
- Cell grouping into rows and columns
- Data detection (emails, phone numbers, URLs)
- Export to tab-separated format
- Camera lens smudge detection

### Foundation Models
Various demos showcase:
- On-device AI processing (privacy-first)
- Guided generation and tool calling
- Dynamic content generation
- Natural language understanding

### Speech Recognition
The transcription app includes:
- Real-time audio recording
- Advanced transcription with Speech Analyzer
- Story/narrative transcription models

## 📝 License

Each demo application includes its own `LICENSE.txt` file. Please refer to individual project licenses.

## 🔗 Resources

- [Apple Developer Documentation](https://developer.apple.com/documentation/)
- [WWDC 2024 Sessions](https://developer.apple.com/videos/)
- [Vision Framework](https://developer.apple.com/documentation/vision)
- [Foundation Models](https://developer.apple.com/machine-learning/)

## 🤝 Contributing

This is a research and learning repository. Feel free to:
- Explore the code and documentation
- Open issues for questions or discussions
- Submit pull requests with improvements or fixes

## 📧 Contact

For questions or feedback, please open an issue in this repository.

---

**Note**: These applications are based on Apple sample code and WWDC presentations, adapted for learning and research purposes.

