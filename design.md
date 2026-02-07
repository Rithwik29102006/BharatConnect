# BharatContent Repurposer - Design Document

## 1. System Architecture Overview

BharatContent Repurposer follows a serverless, event-driven architecture built on AWS services. The system consists of five main layers:

**Flow Overview**:
1. User uploads content via React frontend
2. API Gateway routes request to Lambda functions
3. Content stored in S3, processing job queued
4. AI Processing Layer handles transcription, translation, and generation
5. Media Generation creates platform-specific outputs
6. Results stored in S3 and returned to user

The architecture prioritizes scalability, cost-efficiency, and rapid development suitable for a hackathon environment.

## 2. Component Diagram Description

### 2.1 Frontend (React)
**Purpose**: User interface for content upload and output management

**Components**:
- Upload component with drag-and-drop
- Language selector
- Platform selection checkboxes
- Processing status dashboard
- Output preview gallery
- Download/share interface

**Technology**: React.js, Material-UI, Axios for API calls

### 2.2 Backend API
**Purpose**: Handle requests, orchestrate processing, manage state

**Components**:
- API Gateway for REST endpoints
- Lambda functions for business logic
- DynamoDB for job tracking and metadata
- SQS for job queuing

**Key Endpoints**:
- `POST /upload` - Initiate content upload
- `GET /status/{jobId}` - Check processing status
- `GET /outputs/{jobId}` - Retrieve generated content
- `POST /translate` - Request translation
- `GET /download/{outputId}` - Download specific output

### 2.3 AI Processing Layer
**Purpose**: Extract, analyze, and transform content using AI

**Components**:
- AWS Transcribe for speech-to-text
- AWS Bedrock (Claude/Llama) for summarization and adaptation
- AWS Translate for language conversion
- Custom Lambda functions for orchestration

**Capabilities**:
- Audio extraction from video
- Multi-language transcription
- Context-aware summarization
- Cultural adaptation logic
- Content optimization for platforms

### 2.4 Media Generation
**Purpose**: Create platform-specific visual and text outputs

**Components**:
- FFmpeg Lambda layer for video processing
- PIL/Pillow for image generation
- AWS Polly for text-to-speech (optional)
- Template engine for posters

**Outputs**:
- Short video clips (MP4)
- WhatsApp posters (PNG/JPG)
- Subtitle files (SRT)
- Text summaries (JSON/TXT)

### 2.5 Storage
**Purpose**: Persist uploaded content and generated outputs

**Components**:
- S3 buckets for media storage
- DynamoDB for metadata and job status
- CloudFront for content delivery (optional)

**Buckets**:
- `input-content` - Original uploads
- `processed-outputs` - Generated content
- `temp-processing` - Intermediate files

## 3. AI Pipeline Design

### Step 1: Input Ingestion
- Validate file format and size
- Upload to S3 input bucket
- Generate unique job ID
- Create job record in DynamoDB
- Return job ID to user

### Step 2: Speech/Text Extraction
**For Video**:
- Extract audio track using FFmpeg
- Send to AWS Transcribe
- Receive timestamped transcript
- Store transcript in S3

**For Article**:
- Parse text input
- Clean and normalize content
- Store in DynamoDB

### Step 3: LLM Processing
- Send transcript/article to AWS Bedrock
- Request multiple summary lengths
- Extract key messages and CTAs
- Identify main topics and themes
- Generate platform-specific variations

**Prompt Template**:
```
Summarize the following content for [platform].
Create a [length] summary that:
- Captures the main message
- Includes a call-to-action
- Uses simple, engaging language
- Is culturally appropriate for Indian audience

Content: [transcript]
```

### Step 4: Translation
- Detect source language
- Translate to selected target languages using AWS Translate
- Post-process for cultural nuances
- Validate translation quality
- Store translations in DynamoDB

### Step 5: Cultural Adaptation
- Replace foreign references with Indian equivalents
- Adjust idioms and expressions
- Modify examples for local context
- Ensure cultural sensitivity
- Adapt tone for regional preferences

**Adaptation Rules**:
- Currency: $ → ₹
- Measurements: Miles → Kilometers
- Examples: Replace Western brands with Indian equivalents
- Festivals: Map to Indian festivals when relevant

### Step 6: Media Creation
**Short Videos**:
- Identify key segments using transcript timestamps
- Extract 15-60 second clips
- Add text overlays with captions
- Apply aspect ratio transformations
- Generate thumbnails

**Posters**:
- Select template based on content type
- Add translated text
- Include branding elements
- Optimize for WhatsApp (800x800px)
- Export as PNG/JPG

**SMS Summaries**:
- Extract core message
- Compress to 160 characters
- Maintain clarity and CTA
- Translate if needed

### Step 7: Output Packaging
- Organize outputs by platform
- Generate download links
- Create metadata JSON
- Update job status to "completed"
- Send notification (optional)

## 4. AWS Service Mapping

### API Gateway
- REST API endpoints
- Request validation
- CORS configuration
- API key management
- Throttling and rate limiting

### Lambda Functions
**upload-handler**: Process upload requests, store in S3
**transcribe-processor**: Trigger and monitor Transcribe jobs
**ai-summarizer**: Call Bedrock for summarization
**translator**: Handle translation requests
**video-generator**: Create short video clips
**poster-generator**: Generate WhatsApp posters
**status-checker**: Return job status to frontend

### S3
**Buckets**:
- `bharatcontent-input`: Original uploads
- `bharatcontent-output`: Generated content
- `bharatcontent-temp`: Processing files

**Lifecycle Policies**:
- Delete temp files after 1 day
- Delete all content after 7 days

### Bedrock
- Model: Claude 3 Haiku or Llama 2
- Use for summarization and cultural adaptation
- Streaming responses for faster processing
- Token optimization for cost control

### Transcribe
- Automatic language detection
- Support for Indian English and Hindi
- Custom vocabulary for better accuracy
- Speaker identification

### Translate
- Batch translation for efficiency
- Support for 8+ Indian languages
- Custom terminology for brand names

### Polly (Optional)
- Text-to-speech for video voiceovers
- Neural voices for natural sound
- Multi-language support

### DynamoDB
**Tables**:
- `Jobs`: Track processing status
- `Outputs`: Metadata for generated content
- `Users`: Basic user information (if auth implemented)

### SQS
- Queue for processing jobs
- Dead letter queue for failed jobs
- FIFO queue for ordered processing

### CloudWatch
- Lambda function logs
- Performance metrics
- Error tracking
- Custom dashboards

## 5. Data Flow

### Request Lifecycle

**Step 1: Upload**
1. User selects file and preferences in React UI
2. Frontend calls `POST /upload` with file and metadata
3. API Gateway validates request
4. Lambda uploads file to S3 input bucket
5. Job record created in DynamoDB with status "uploaded"
6. Job ID returned to frontend

**Step 2: Processing Initiation**
1. S3 upload triggers Lambda function
2. Job status updated to "processing"
3. Message sent to SQS queue
4. Worker Lambda picks up job from queue

**Step 3: Content Analysis**
1. If video: Extract audio, send to Transcribe
2. If article: Parse and clean text
3. Wait for transcription completion
4. Store transcript in S3 and DynamoDB

**Step 4: AI Transformation**
1. Send transcript to Bedrock for summarization
2. Generate multiple summary variations
3. Request translations for selected languages
4. Apply cultural adaptation rules
5. Store results in DynamoDB

**Step 5: Media Generation**
1. Trigger video-generator Lambda for short clips
2. Trigger poster-generator Lambda for images
3. Generate SMS summaries
4. Create subtitle files
5. Store all outputs in S3 output bucket

**Step 6: Completion**
1. Update job status to "completed"
2. Generate signed URLs for downloads
3. Store output metadata in DynamoDB
4. Frontend polls status endpoint and displays results

**Step 7: Download**
1. User clicks download button
2. Frontend calls `GET /download/{outputId}`
3. Lambda generates temporary signed URL
4. User downloads content directly from S3

## 6. Security Considerations

### Authentication
- API key-based authentication for MVP
- JWT tokens for future user accounts
- Rate limiting per API key
- Session management for frontend

### Secure Storage
- S3 bucket encryption at rest (AES-256)
- Encryption in transit (HTTPS/TLS)
- Signed URLs with expiration (1 hour)
- Private buckets with IAM policies
- No public read access

### Input Validation
- File type whitelist (MP4, MOV, AVI, TXT)
- File size limits (500MB max)
- Content scanning for malware
- SQL injection prevention
- XSS protection in text inputs
- Sanitize user-provided text

### API Security
- CORS configuration for allowed origins
- API Gateway throttling (100 req/min)
- Lambda execution role with least privilege
- Secrets stored in AWS Secrets Manager
- No hardcoded credentials

### Data Privacy
- Automatic content deletion after 7 days
- No PII collection in MVP
- Anonymized logging
- GDPR-ready architecture for future

## 7. Deployment Strategy

### Development Environment
- Local React development server
- AWS SAM for local Lambda testing
- LocalStack for AWS service emulation
- Git for version control

### CI/CD Pipeline
- GitHub repository for code
- GitHub Actions for automated deployment
- Separate dev and prod environments
- Infrastructure as Code using AWS SAM/CloudFormation

### Deployment Steps
1. **Frontend**: Build React app, deploy to S3, serve via CloudFront
2. **Backend**: Package Lambda functions, deploy via SAM CLI
3. **Infrastructure**: Deploy CloudFormation stack with all resources
4. **Configuration**: Set environment variables and secrets
5. **Testing**: Run smoke tests on deployed endpoints

### Monitoring
- CloudWatch dashboards for key metrics
- Lambda error alerts
- S3 storage monitoring
- API Gateway request tracking
- Cost monitoring and alerts

### Rollback Strategy
- CloudFormation stack rollback on failure
- Lambda versioning and aliases
- S3 versioning for critical data
- Database backups before schema changes

## 8. Future Enhancements

### Mobile App
- Native Android/iOS apps
- Offline processing capabilities
- Camera integration for direct recording
- Push notifications for job completion
- In-app content preview and editing

### Analytics Dashboard
- Content performance metrics
- Platform-wise engagement tracking
- Language preference insights
- User behavior analytics
- A/B testing for content variations
- ROI tracking for business users

### Auto Publishing
- Direct integration with Instagram, YouTube, WhatsApp Business API
- Scheduled posting
- Multi-account management
- Auto-hashtag generation
- Cross-platform campaign management

### Festival-Aware Content
- Automatic festival detection based on calendar
- Festival-specific templates and themes
- Greeting message generation
- Cultural event recommendations
- Seasonal content suggestions
- Regional festival customization

### Additional Features
- Collaborative workspaces for teams
- Content calendar and planning
- Brand kit management (logos, colors, fonts)
- Advanced video editing tools
- Voice cloning for consistent narration
- AI-powered thumbnail optimization
- Sentiment analysis for content
- Competitor content analysis
- Multi-user accounts with roles
- White-label solution for agencies
