# Requirements Document: Legal-Vani

## Introduction

Legal-Vani is an AI-powered voice-first legal assistance platform designed to help Indian citizens access legal rights and step-by-step guidance in their local language. The platform prioritizes accessibility for low-literacy users, operates efficiently under low-bandwidth conditions, and provides simplified legal explanations with actionable guidance.

## Glossary

- **System**: The Legal-Vani platform including frontend, backend, and AWS services
- **User**: An Indian citizen seeking legal assistance
- **Voice_Input_Module**: Component handling voice recording and transcription
- **AI_Legal_Engine**: AWS Bedrock-powered component that analyzes legal issues
- **Document_Generator**: Component that creates complaint draft PDFs
- **Case**: A user's legal issue submission with associated AI analysis
- **Emergency_Flag**: Boolean indicator for urgent legal situations requiring immediate attention
- **Legal_Category**: Predefined classification of legal issues (delayed salary, domestic violence, land dispute, cyber fraud, consumer complaint, police complaint, labour rights)

## Requirements

### Requirement 1: Voice Input and Transcription

**User Story:** As a user with low literacy, I want to describe my legal issue using voice in my local language, so that I can access legal assistance without typing.

#### Acceptance Criteria

1. WHEN a user clicks the voice input button, THE Voice_Input_Module SHALL activate the microphone and begin recording
2. WHEN voice recording is active, THE System SHALL provide visual feedback indicating recording status
3. WHEN a user stops recording, THE Voice_Input_Module SHALL send the audio to AWS Transcribe for conversion to text
4. WHEN transcription completes, THE System SHALL display the transcribed text to the user for confirmation
5. WHERE the user prefers text input, THE System SHALL provide a text input alternative to voice recording
6. IF transcription fails, THEN THE System SHALL display an error message and allow the user to retry

### Requirement 2: Multilingual Support

**User Story:** As a user who speaks an Indian regional language, I want to interact with the system in my preferred language, so that I can understand legal information clearly.

#### Acceptance Criteria

1. WHEN a user first accesses the platform, THE System SHALL prompt for language preference selection
2. THE System SHALL support Hindi, English, and other major Indian languages for user interface
3. WHEN a user selects a language preference, THE System SHALL store this preference in the database
4. WHEN displaying content, THE System SHALL render all UI elements in the user's preferred language
5. WHEN a user changes language preference, THE System SHALL update all displayed content immediately

### Requirement 3: AI Legal Analysis

**User Story:** As a user with a legal issue, I want the AI to understand my problem and provide relevant legal information, so that I know my rights and options.

#### Acceptance Criteria

1. WHEN a user submits a legal issue description, THE AI_Legal_Engine SHALL analyze the input using AWS Bedrock
2. THE AI_Legal_Engine SHALL classify the issue into one of the predefined Legal_Categories
3. THE AI_Legal_Engine SHALL generate a response in strict JSON format containing issue_category, rights_explanation, step_by_step_actions, authority_to_approach, documents_required, and emergency_flag
4. WHEN the issue indicates urgency, THE AI_Legal_Engine SHALL set emergency_flag to true
5. THE AI_Legal_Engine SHALL provide simplified legal explanations suitable for users with low legal literacy
6. WHEN AI analysis completes, THE System SHALL store the response in the database associated with the Case

### Requirement 4: Step-by-Step Guidance Display

**User Story:** As a user seeking legal help, I want clear step-by-step actions I can take, so that I know exactly what to do next.

#### Acceptance Criteria

1. WHEN AI analysis completes, THE System SHALL display the rights explanation in large, readable text
2. THE System SHALL display step-by-step actions as a numbered list with clear visual hierarchy
3. THE System SHALL display the authority to approach with contact information when available
4. THE System SHALL display required documents as a checklist
5. WHEN emergency_flag is true, THE System SHALL prominently display emergency contact information and urgent action steps
6. THE System SHALL use minimal text and large buttons optimized for low-literacy users

### Requirement 5: Complaint Draft Generation

**User Story:** As a user who needs to file a complaint, I want to generate a properly formatted complaint document, so that I can submit it to the relevant authority.

#### Acceptance Criteria

1. WHEN a user requests a complaint draft, THE Document_Generator SHALL create a PDF document based on the Case information
2. THE Document_Generator SHALL include the user's issue description, relevant legal rights, and structured complaint format
3. THE Document_Generator SHALL format the document according to Indian legal complaint standards
4. WHEN PDF generation completes, THE System SHALL upload the document to AWS S3
5. THE System SHALL provide a download link to the user for the generated PDF
6. THE System SHALL store the S3 URL in the database associated with the Case

### Requirement 6: Low Bandwidth Optimization

**User Story:** As a user in an area with poor internet connectivity, I want the platform to work efficiently with limited bandwidth, so that I can access legal assistance despite connectivity constraints.

#### Acceptance Criteria

1. THE System SHALL compress voice recordings before transmission to reduce bandwidth usage
2. THE System SHALL use progressive loading for UI elements to display content as it becomes available
3. THE System SHALL provide text-based fallbacks when voice features cannot load
4. WHEN network connectivity is poor, THE System SHALL display a low-connectivity mode indicator
5. THE System SHALL cache frequently accessed content locally to reduce repeated network requests
6. THE System SHALL implement request timeouts and retry logic for failed network operations

### Requirement 7: User Authentication and Case Management

**User Story:** As a returning user, I want to access my previous cases and continue where I left off, so that I can track my legal issues over time.

#### Acceptance Criteria

1. WHEN a new user accesses the platform, THE System SHALL allow registration using phone number or email
2. THE System SHALL store user information including phone_or_email, preferred_language, and created_at timestamp
3. WHEN a user creates a case, THE System SHALL associate it with the user's account
4. WHEN a user logs in, THE System SHALL display a list of their previous cases
5. WHEN a user selects a previous case, THE System SHALL display the full case details including AI analysis and generated documents
6. THE System SHALL implement secure session management with appropriate timeout periods

### Requirement 8: Data Security and Privacy

**User Story:** As a user sharing sensitive legal information, I want my data to be secure and private, so that my personal legal issues remain confidential.

#### Acceptance Criteria

1. THE System SHALL use HTTPS for all client-server communication
2. THE System SHALL not permanently store raw voice recordings after transcription completes
3. THE System SHALL encrypt sensitive data at rest in the database
4. THE System SHALL encrypt documents stored in AWS S3
5. THE System SHALL implement rate limiting to prevent abuse and denial-of-service attacks
6. THE System SHALL log access to sensitive data for security auditing
7. WHEN a user deletes their account, THE System SHALL remove all associated personal data within 30 days

### Requirement 9: Voice Output and Audio Playback

**User Story:** As a user with low literacy, I want to hear legal information read aloud, so that I can understand it without reading text.

#### Acceptance Criteria

1. WHERE audio playback is enabled, THE System SHALL provide a button to play audio for each text section
2. WHEN a user clicks the audio playback button, THE System SHALL use AWS Polly to convert text to speech in the user's preferred language
3. THE System SHALL provide playback controls including play, pause, and stop
4. THE System SHALL indicate audio playback status with clear visual feedback
5. WHEN audio playback completes, THE System SHALL reset the playback button to initial state

### Requirement 10: Legal Category Selection

**User Story:** As a user who knows my issue category, I want to select it directly, so that I can get faster assistance without describing everything.

#### Acceptance Criteria

1. THE System SHALL display all supported Legal_Categories as large, icon-based buttons
2. WHEN a user selects a category, THE System SHALL pre-populate the issue category field
3. WHEN a user selects a category, THE System SHALL provide category-specific prompts to guide issue description
4. THE System SHALL support the following categories: Delayed salary, Domestic violence, Land dispute, Cyber fraud, Consumer complaint, Police complaint, Labour rights
5. WHERE a user's issue doesn't fit predefined categories, THE System SHALL provide an "Other" option with free-form description

### Requirement 11: Error Handling and User Feedback

**User Story:** As a user encountering technical issues, I want clear error messages and recovery options, so that I can complete my task despite errors.

#### Acceptance Criteria

1. WHEN an error occurs, THE System SHALL display a user-friendly error message in the user's preferred language
2. IF AWS Transcribe fails, THEN THE System SHALL allow the user to retry voice input or switch to text input
3. IF AWS Bedrock fails, THEN THE System SHALL display an error message and save the user's input for retry
4. IF PDF generation fails, THEN THE System SHALL notify the user and provide an option to retry
5. WHEN network requests timeout, THE System SHALL display a timeout message and provide a retry button
6. THE System SHALL log all errors to AWS CloudWatch for monitoring and debugging

### Requirement 12: Response Time and Performance

**User Story:** As a user seeking urgent legal help, I want the system to respond quickly, so that I can take timely action.

#### Acceptance Criteria

1. WHEN a user submits voice input, THE Voice_Input_Module SHALL begin transcription within 2 seconds
2. WHEN transcription completes, THE AI_Legal_Engine SHALL begin analysis within 1 second
3. THE AI_Legal_Engine SHALL complete analysis and return results within 10 seconds for 95% of requests
4. WHEN a user requests PDF generation, THE Document_Generator SHALL complete within 5 seconds
5. THE System SHALL display loading indicators during all processing operations
6. THE System SHALL implement caching for AI responses to common legal questions to improve response time
