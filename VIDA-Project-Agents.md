# VIDA Project Agents

This page provides an overview of the various AI-powered agents being developed as part of the VIDA (Virtual Instructional Design Assistant) project. Each agent addresses specific instructional design needs and is developed within its own repository.

## Current Agents

### Voice Agent
- **Repository**: [Voice Agent Repository](https://github.com/vida-project/voice-agent)
- **Description**: The Voice Agent provides speech-to-text and text-to-speech capabilities for educators, enabling more accessible content creation and consumption. It can be integrated into various VIDA tools to add voice interaction capabilities.
- **Key Features**:
  - Audio transcription for lecture recordings
  - Text-to-speech for creating accessible audio versions of text content
  - Voice command interface for hands-free operation of VIDA tools
  - Pronunciation guidance for language learning applications
- **Status**: Under development - Phase 1
- **Integration Points**: Can be integrated with Syllabus Creator, Alt Tag Generator, and other VIDA tools
- **Technical Stack**: Python, Hugging Face speech models, Streamlit for interface
- **Lead Developer**: [Developer Name]

### Definition Match Game Agent
- **Details page**: [Link to VIDA Agents: Word Definition Memory Game in VIDAHub Wiki](https://github.com/RutgersGRID/VIDAHub/wiki/VIDA-Agent:-Word-Definition-Memory-Game)
- **Repository**: [Link on Streamlink Cloud](https://defmatchdemo.streamlit.app/)
- **Description**: An agent that generates memory match games using terms and their definitions, creating interactive learning activities that help students reinforce vocabulary and concept comprehension through engaging gameplay.
- **Status**: Under development - Phase 1

### Learning Objectives Agent
- **Repository**: [Link to repo](https://github.com/RutgersGRID/VIDA_Learning_Objectives)
- **Streamlit Cloud** - [Link](https://uoes-learning-objectives.streamlit.app/)
- **Agent Evaluation** - [Link](https://github.com/RutgersGRID/VIDAHub/wiki/VIDA-Agent-Evaluation:-Learning-Objectives)
- **Description**: An agent that helps educators create, align, and manage learning objectives for their courses, ensuring proper alignment with curriculum standards and providing suggestions for assessment methods.
- **Status**: Under development - Phase 1

## Planned Agents

### Alt Tag Generator Agent
- **Repository**: [Coming Soon]
- **Description**: An agent focused on generating appropriate alternative text descriptions for images to improve content accessibility.
- **Status**: Planned - Phase 1

### Syllabus Creator Agent
- **Repository**: [Coming Soon]
- **Description**: An agent designed to help faculty create comprehensive, well-structured course syllabi with minimal effort.
- **Status**: Planned - Phase 1

### Educational Game Creator Agent
- **Repository**: [Coming Soon]
- **Description**: An agent that enables educators to design engaging educational games aligned with learning objectives.
- **Status**: Planned - Phase 2

### Character Creator Agent
- **Repository**: [Coming Soon]
- **Description**: An agent for generating engaging characters for educational narratives and scenarios.
- **Status**: Planned - Phase 2

### Chatbot Pattern Agent
- **Repository**: [Coming Soon]
- **Description**: A reusable pattern for creating educational chatbots that can be customized for different instructional contexts, providing conversational support for students.
- **Status**: Planned - Phase 2

### RAG Pattern Agent
- **Repository**: [Coming Soon]
- **Description**: An agent implementing Retrieval-Augmented Generation (RAG) for context-aware information retrieval and response generation based on educational content repositories.
- **Status**: Planned - Phase 2

### Text-to-Speech Agent
- **Repository**: [Coming Soon] 
- **Description**: An agent that converts written text to natural-sounding speech, enhancing accessibility and creating audio versions of educational content.
- **Status**: Planned - Phase 2

### Speech-to-Text Agent
- **Repository**: [Coming Soon]
- **Description**: An agent that accurately transcribes spoken language to text, enabling voice-based input and content creation for educators.
- **Status**: Planned - Phase 2

### Vision to Alt Tags Agent
- **Repository**: [Coming Soon]
- **Description**: An agent that uses computer vision models to analyze images and automatically generate appropriate alternative text descriptions, improving accessibility and saving time for educators.
- **Status**: Planned - Phase 2

### Video Summarization Agent
- **Repository**: [Coming Soon]
- **Description**: An agent that analyzes educational videos to create concise summaries, chapter markers, and key point extraction, making video content more accessible and easier to navigate.
- **Status**: Planned - Phase 2

### GRID Visual Novel Engine Agent
- **Repository**: [Coming Soon]
- **Description**: An agent that assists educators in creating educational visual novels and interactive narratives using a spreadsheet-based approach, generating game dialog, story branches, character interactions, and exporting to a playable format.
- **Status**: Planned - Phase 2

## Agent Development Roadmap

### Phase 1 (Months 1-4)
- Voice Agent - Initial Development
- Alt Tag Generator Agent - Initial Development
- Syllabus Creator Agent - Planning
- Definition Match Game Agent - Advanced Features
- Learning Objectives Agent - Advanced Features

### Phase 2 (Months 5-8)
- Voice Agent - Enhanced Features
- Alt Tag Generator Agent - Enhanced Features
- Syllabus Creator Agent - Initial Development
- Educational Game Creator Agent - Initial Development
- Character Creator Agent - Planning
- Chatbot Pattern Agent - Initial Development
- RAG Pattern Agent - Planning
- Text-to-Speech Agent - Initial Development
- Speech-to-Text Agent - Initial Development
- Vision to Alt Tags Agent - Planning
- Video Summarization Agent - Planning
- Definition Match Game Agent - Enhanced Features
- Learning Objectives Agent - Enhanced Features
- GRID Visual Novel Engine Agent - Planning

### Phase 3 (Months 9-12+)
- All agents - Advanced features and integration
- RAG Pattern Agent - Initial Development
- Vision to Alt Tags Agent - Initial Development
- Video Summarization Agent - Initial Development
- Definition Match Game Agent - Initial Development
- Learning Objectives Agent - Initial Development
- GRID Visual Novel Engine Agent - Initial Development
- User-created agent specification platform

## Contributing to Agent Development

If you're interested in contributing to any of these agents, please follow these steps:

1. Check the specific agent's repository for open issues
2. Review the [Contributing Guidelines](Contributing-Guidelines)
3. Set up your development environment following the [Getting Started Guide](Getting-Started)
4. Pick an issue to work on or propose a new feature
5. Submit a pull request following our workflow process

## Agent Integration Framework

All VIDA agents follow a common integration framework to ensure they can work together seamlessly. This includes:

- Standardized API endpoints
- Common authentication mechanisms
- Consistent data exchange formats
- Shared UI components and patterns
- Unified deployment infrastructure

For more details on the technical implementation of our agent integration framework, see the [Technical Architecture](Project-Architecture) documentation.

---

*Last updated: May 8, 2025*