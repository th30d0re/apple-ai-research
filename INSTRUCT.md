# Repository Structure & Contribution Guide

## 📂 Repository Structure

This repository is organized as an educational archive of Apple AI frameworks and technologies. Here's the complete structure:

```
Research/
├── README.md                          # Main repository documentation
├── INSTRUCT.md                        # This file - structure and contribution guide
├── .gitignore                         # Git ignore rules for Xcode/macOS
│
└── Apple/
    └── AI/
        ├── Docs/                      # Documentation and transcripts
        │   └── FoundationModels/
        │       ├── Bring_advanced_speech-to-text_to_your_app_with_Speech_Analyzer.md
        │       ├── Deep_dive_into_Foundation_Models_Framework.md
        │       ├── Discover_machine_learning_and_AI_frameworks_on_Apple_plaforms.md
        │       ├── Explore_prompt_design_and_Safety_for_foundation_models.md
        │       ├── Meet_the_Foundation_Models_framework.md
        │       └── Read_docs_using_the_vision_framework.md
        │
        └── demoApps/                  # Sample applications and code
            ├── AddingIntelligentAppFeaturesWithGenerativeModels/
            │   ├── Configuration/
            │   ├── FoundationModelsTripPlanner/
            │   │   ├── FoundationModelsTripPlanner.xcodeproj/
            │   │   └── FoundationModelsTripPlanner/
            │   │       ├── Model/           # Data models and business logic
            │   │       ├── Views/           # SwiftUI views
            │   │       └── Resources/       # Assets, images, data files
            │   ├── LICENSE.txt
            │   └── README.md
            │
            ├── BringingAdvancedSpeechToTextCapabilitiesToYourApp/
            │   ├── Configuration/
            │   ├── SwiftTranscriptionSampleApp.xcodeproj/
            │   └── SwiftTranscriptionSampleApp/
            │       ├── Helpers/             # Utilities and helpers
            │       ├── Models/              # Data models
            │       ├── Recording and Transcription/
            │       └── Views/               # SwiftUI views
            │
            ├── GenerateDynamicGameContentWithGuidedGenerationAndTools/
            │   ├── Configuration/
            │   └── FoundationModelsCoffeeGame/
            │       ├── FoundationModelsCoffeeGame.xcodeproj/
            │       └── FoundationModelsCoffeeGame/
            │           ├── GenerateDialog/   # AI dialog generation
            │           ├── GenerateEncounters/ # AI encounter generation
            │           ├── MainMenu/
            │           ├── OrderCoffee/
            │           ├── SpriteKitScene/   # Game scene and sprites
            │           ├── ToolCalling/      # Tool calling examples
            │           └── Resources/        # Game assets
            │
            └── RecognizingTablesWithinADocument/
                ├── Configuration/
                ├── Vision-ReadingDocuments.xcodeproj/
                ├── Assets/                  # Sample documents
                ├── Camera/                  # Camera capture utilities
                └── Views/                   # SwiftUI views
```

## 🎯 Repository Purpose

This repository serves as:

1. **Educational Archive** - Preserving Apple AI/ML framework knowledge and examples
2. **Code Reference** - Real-world implementations of Foundation Models, Vision, and Speech frameworks
3. **Learning Resource** - Documentation and working examples for developers
4. **Research Collection** - Organized materials from WWDC sessions and Apple documentation

## 📝 Content Categories

### 1. Documentation (`/Apple/AI/Docs/`)

Transcripts and detailed documentation from WWDC sessions and Apple Developer resources:

- **Foundation Models** - On-device generative AI capabilities
- **Vision Framework** - Computer vision and document understanding
- **Speech Framework** - Advanced speech recognition and transcription
- **Prompt Design** - Best practices for working with AI models
- **Safety Guidelines** - Responsible AI implementation

### 2. Demo Applications (`/Apple/AI/demoApps/`)

Complete, buildable Xcode projects demonstrating:

- **Trip Planner** - Foundation Models with tool calling and guided generation
- **Speech Transcription** - Advanced speech-to-text with Speech Analyzer
- **Coffee Game** - Dynamic content generation for gaming
- **Document Reader** - Table recognition and data extraction with Vision

## 🤝 How to Contribute

### Types of Contributions Welcome

1. **Additional Documentation**
   - WWDC session transcripts
   - Framework deep-dives
   - Tutorial write-ups
   - Best practices guides

2. **Demo Applications**
   - New sample projects using Apple AI frameworks
   - Improvements to existing demos
   - Bug fixes and optimizations
   - UI/UX enhancements

3. **Code Examples**
   - Standalone code snippets
   - Integration examples
   - Performance optimizations
   - Testing strategies

4. **Resources**
   - Links to related materials
   - Community discussions
   - Research papers
   - Use case examples

### Contribution Guidelines

#### For Documentation

1. **Format**: Use Markdown (.md) files
2. **Location**: Place in appropriate subdirectory under `/Apple/AI/Docs/`
3. **Structure**: Include clear headings, code blocks, and examples
4. **Attribution**: Credit original sources (WWDC sessions, Apple docs, etc.)
5. **Naming**: Use descriptive, underscored names (e.g., `Deep_dive_into_topic.md`)

#### For Demo Applications

1. **Requirements**:
   - Must build and run without errors
   - Include a README.md with:
     - Description of what the demo does
     - Requirements (iOS/macOS version, Xcode version)
     - How to run the demo
     - Key features demonstrated
   - Include appropriate LICENSE.txt
   - Follow Apple's sample code structure

2. **Code Quality**:
   - Use Swift 6.0+ features where appropriate
   - Follow Swift naming conventions
   - Add comments for complex logic
   - Use SwiftUI for UI (when applicable)
   - Implement proper error handling

3. **Project Structure**:
   ```
   YourDemoApp/
   ├── Configuration/
   │   └── SampleCode.xcconfig
   ├── YourApp.xcodeproj/
   ├── YourApp/
   │   ├── Model/
   │   ├── Views/
   │   ├── Resources/
   │   └── [App].swift
   ├── LICENSE.txt
   └── README.md
   ```

4. **Assets**:
   - Use reasonable file sizes for images/media
   - Compress assets where possible
   - Don't include unnecessary build artifacts

#### Code Style

- **Swift**: Follow [Swift API Design Guidelines](https://swift.org/documentation/api-design-guidelines/)
- **Formatting**: Use 4 spaces for indentation
- **Comments**: Explain "why" not "what"
- **Naming**: Clear, descriptive names for files, types, and functions

### Submission Process

1. **Fork the Repository**
   ```bash
   # Visit https://github.com/th30d0re/apple-ai-research
   # Click "Fork" button
   ```

2. **Clone Your Fork**
   ```bash
   git clone https://github.com/YOUR_USERNAME/apple-ai-research.git
   cd apple-ai-research
   ```

3. **Create a Feature Branch**
   ```bash
   git checkout -b feature/your-feature-name
   # or
   git checkout -b docs/your-doc-name
   ```

4. **Make Your Changes**
   - Add your documentation or code
   - Test thoroughly (for code contributions)
   - Update relevant README files

5. **Commit Your Changes**
   ```bash
   git add .
   git commit -m "Add: Brief description of your contribution"
   ```

   Commit message prefixes:
   - `Add:` - New features or content
   - `Update:` - Improvements to existing content
   - `Fix:` - Bug fixes
   - `Docs:` - Documentation changes
   - `Refactor:` - Code refactoring

6. **Push to Your Fork**
   ```bash
   git push origin feature/your-feature-name
   ```

7. **Create a Pull Request**
   - Go to the original repository
   - Click "New Pull Request"
   - Select your fork and branch
   - Provide a clear description of your changes

### Pull Request Guidelines

Your PR description should include:

- **What**: What does this PR add/change?
- **Why**: Why is this change needed?
- **How**: How does it work (for complex changes)?
- **Testing**: How have you tested this (for code)?
- **Screenshots**: If applicable (for UI changes)

Example:
```markdown
## Description
Adds a new demo application showing image generation with Foundation Models

## What's Included
- Complete Xcode project
- Sample prompts and configurations
- Documentation on image generation APIs

## Testing
- Tested on iOS 18.0 simulator
- Tested on physical iPhone 15 Pro
- All build warnings resolved
```

## 🔍 Finding What to Contribute

### Good First Contributions

- Fix typos in documentation
- Improve README files
- Add code comments to existing demos
- Create simple demo projects
- Add links to related resources

### Ideas for Contributions

1. **Documentation Needs**:
   - Transcripts from additional WWDC sessions
   - Framework comparison guides
   - Migration guides between versions
   - Common pitfalls and solutions

2. **Demo App Ideas**:
   - Text summarization with Foundation Models
   - Image classification with Vision
   - Real-time translation with Speech
   - Sentiment analysis applications
   - Accessibility features using AI

3. **Improvements Needed**:
   - Performance optimization examples
   - Unit tests for demo apps
   - Accessibility improvements
   - Dark mode support
   - iPad/Mac Catalyst support

## 📋 Issue Reporting

Found a bug or have a suggestion?

1. **Check Existing Issues**: Search to avoid duplicates
2. **Create New Issue**: Use appropriate template
3. **Provide Details**:
   - Clear title
   - Steps to reproduce (for bugs)
   - Expected vs actual behavior
   - Environment (Xcode version, OS version, device)
   - Screenshots if relevant

## 🏷️ Repository Tags/Topics

When sharing this repository, use these topics:
- `swift`
- `apple`
- `ios`
- `macos`
- `ai`
- `machine-learning`
- `vision-framework`
- `foundation-models`
- `speech-recognition`
- `xcode`
- `swiftui`
- `wwdc`
- `educational`
- `sample-code`

## 📜 Licensing

- Each demo application includes its own LICENSE.txt
- Respect Apple's sample code licenses
- When contributing, ensure you have the right to share the code
- Documentation should credit original sources

## 🙏 Acknowledgments

Contributions should acknowledge:
- Original Apple sample code sources
- WWDC session numbers and presenters
- Community contributors
- Related research or resources

## 📞 Questions?

- **Issues**: For bugs or feature requests
- **Discussions**: For general questions (if enabled)
- **Pull Requests**: For proposing specific changes

---

## Quick Commands Reference

```bash
# Clone the repository
git clone https://github.com/th30d0re/apple-ai-research.git

# Open a demo app
cd Apple/AI/demoApps/[AppName]
open *.xcodeproj

# Check for updates
git pull origin main

# Create a new branch
git checkout -b feature/your-contribution

# View repository structure
tree -L 3 -I 'DerivedData|xcuserdata|.DS_Store'
```

---

**Remember**: This is an educational archive. The goal is to preserve knowledge and help others learn about Apple's AI/ML frameworks. Quality over quantity, and always respect licensing and attribution requirements.

