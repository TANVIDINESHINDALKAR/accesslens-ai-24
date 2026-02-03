# Design Document: AccessLens AI

## Overview

AccessLens AI is a cloud-native AI system that analyzes images of public spaces to assess accessibility for people with mobility challenges. The system employs modern computer vision techniques, specifically YOLO-based object detection, to identify accessibility features and generate quantitative accessibility scores with categorical classifications.

The system is designed as a microservices architecture to ensure scalability, maintainability, and independent deployment of components. It processes images through a multi-stage pipeline: image preprocessing, feature detection using deep learning models, scoring algorithm application, and structured result generation.

## Architecture

### System Architecture Overview

```mermaid
graph TB
    subgraph "Client Layer"
        UI[Web Interface]
        API_CLIENT[API Clients]
    end
    
    subgraph "API Gateway"
        GATEWAY[API Gateway/Load Balancer]
    end
    
    subgraph "Core Services"
        IMAGE_SERVICE[Image Processing Service]
        AI_SERVICE[AI Analysis Service]
        SCORING_SERVICE[Scoring Service]
        RESULT_SERVICE[Result Management Service]
    end
    
    subgraph "AI/ML Layer"
        YOLO_MODEL[YOLO Detection Model]
        FEATURE_CLASSIFIER[Feature Classifier]
        CONFIDENCE_ESTIMATOR[Confidence Estimator]
    end
    
    subgraph "Data Layer"
        IMAGE_STORE[Image Storage (S3)]
        RESULT_DB[Results Database]
        MODEL_STORE[Model Storage]
    end
    
    UI --> GATEWAY
    API_CLIENT --> GATEWAY
    GATEWAY --> IMAGE_SERVICE
    GATEWAY --> RESULT_SERVICE
    
    IMAGE_SERVICE --> AI_SERVICE
    AI_SERVICE --> SCORING_SERVICE
    SCORING_SERVICE --> RESULT_SERVICE
    
    AI_SERVICE --> YOLO_MODEL
    AI_SERVICE --> FEATURE_CLASSIFIER
    AI_SERVICE --> CONFIDENCE_ESTIMATOR
    
    IMAGE_SERVICE --> IMAGE_STORE
    RESULT_SERVICE --> RESULT_DB
    AI_SERVICE --> MODEL_STORE
```

### Microservices Architecture

The system follows a microservices pattern with the following services:

1. **API Gateway**: Routes requests, handles authentication, rate limiting
2. **Image Processing Service**: Validates, preprocesses, and stores images
3. **AI Analysis Service**: Orchestrates AI model inference for feature detection
4. **Scoring Service**: Applies accessibility scoring algorithms
5. **Result Management Service**: Manages analysis results and provides query capabilities

## Components and Interfaces

### Image Processing Service

**Responsibilities:**
- Image validation and format conversion
- Image preprocessing (resizing, normalization)
- Image storage management
- Metadata extraction

**Interface:**
```json
POST /api/v1/images/upload
{
  "image": "base64_encoded_image_data",
  "metadata": {
    "location_type": "footpath|bus_stop|railway_station|government_building",
    "location_name": "string",
    "coordinates": {"lat": "number", "lng": "number"}
  }
}

Response:
{
  "image_id": "uuid",
  "status": "uploaded|processing|failed",
  "message": "string"
}
```

### AI Analysis Service

**Responsibilities:**
- YOLO model inference for object detection
- Feature classification and confidence scoring
- Accessibility feature identification
- Model version management

**Core AI Models:**
- **Primary Detection Model**: YOLOv8 or YOLOv11 for real-time object detection
- **Feature Classifier**: Custom trained model for accessibility-specific features
- **Confidence Estimator**: Model to assess detection reliability

**Detected Features:**
- Ramps (presence, slope estimation)
- Stairs (presence, handrail detection)
- Surface conditions (smooth, uneven, cracked)
- Pathway obstructions (temporary, permanent)
- Accessibility signage (wheelchair symbols, directional signs)
- Clear width measurements
- Vertical displacement hazards

**Interface:**
```json
POST /api/v1/analysis/detect
{
  "image_id": "uuid",
  "detection_config": {
    "confidence_threshold": 0.5,
    "location_type": "string"
  }
}

Response:
{
  "analysis_id": "uuid",
  "detected_features": [
    {
      "feature_type": "ramp|stairs|obstruction|signage|surface",
      "confidence": 0.95,
      "bounding_box": {"x": 100, "y": 150, "width": 200, "height": 100},
      "attributes": {
        "slope_estimate": "1:12",
        "handrail_present": true,
        "surface_condition": "smooth"
      }
    }
  ],
  "overall_confidence": 0.87
}
```

### Scoring Service

**Responsibilities:**
- Apply weighted scoring algorithms
- Generate accessibility scores (0-100)
- Provide categorical classifications
- Handle location-type specific scoring

**Scoring Algorithm:**
Based on research from accessibility assessment systems, the scoring uses weighted factors:

```
Base Score = 100

Positive Features (add points):
- Ramp present: +15 points
- Accessibility signage: +10 points  
- Clear pathway (>36" width): +10 points
- Smooth surface: +5 points

Negative Features (subtract points):
- Stairs only (no ramp): -25 points
- Obstructions: -15 points (severe), -10 points (moderate), -5 points (minor)
- Uneven surface: -20 points (severe), -10 points (moderate), -5 points (minor)
- Inadequate width (<36"): -15 points
- Vertical displacement: -25 points

Confidence Adjustment:
Final Score = Raw Score * Overall Confidence Factor
```

**Interface:**
```json
POST /api/v1/scoring/calculate
{
  "analysis_id": "uuid",
  "detected_features": [...],
  "location_type": "string"
}

Response:
{
  "score_id": "uuid",
  "accessibility_score": 75,
  "classification": "Partially Accessible",
  "score_breakdown": {
    "positive_factors": 25,
    "negative_factors": -15,
    "confidence_adjustment": -10
  },
  "confidence_level": "high|medium|low"
}
```

### Result Management Service

**Responsibilities:**
- Store and retrieve analysis results
- Provide search and filtering capabilities
- Generate reports and analytics
- Handle result versioning

**Interface:**
```json
GET /api/v1/results/{result_id}

Response:
{
  "result_id": "uuid",
  "image_id": "uuid",
  "analysis_timestamp": "2024-01-15T10:30:00Z",
  "accessibility_score": 75,
  "classification": "Partially Accessible",
  "detected_features": [...],
  "location_metadata": {...},
  "confidence_metrics": {
    "overall_confidence": 0.87,
    "feature_confidences": {...}
  }
}
```

## Data Models

### Image Entity
```json
{
  "image_id": "uuid",
  "original_filename": "string",
  "file_size": "number",
  "format": "jpeg|png",
  "dimensions": {"width": "number", "height": "number"},
  "storage_path": "string",
  "upload_timestamp": "datetime",
  "metadata": {
    "location_type": "string",
    "location_name": "string",
    "coordinates": {"lat": "number", "lng": "number"}
  }
}
```

### Analysis Result Entity
```json
{
  "result_id": "uuid",
  "image_id": "uuid",
  "analysis_timestamp": "datetime",
  "model_version": "string",
  "accessibility_score": "number (0-100)",
  "classification": "Accessible|Partially Accessible|Not Accessible",
  "detected_features": [
    {
      "feature_id": "uuid",
      "feature_type": "string",
      "confidence": "number (0-1)",
      "bounding_box": {"x": "number", "y": "number", "width": "number", "height": "number"},
      "attributes": "object"
    }
  ],
  "confidence_metrics": {
    "overall_confidence": "number (0-1)",
    "detection_quality": "high|medium|low"
  },
  "processing_time_ms": "number"
}
```

### Feature Detection Entity
```json
{
  "feature_id": "uuid",
  "feature_type": "ramp|stairs|obstruction|signage|surface|width|displacement",
  "confidence": "number (0-1)",
  "bounding_box": {
    "x": "number",
    "y": "number", 
    "width": "number",
    "height": "number"
  },
  "attributes": {
    "severity": "minor|moderate|severe|extreme",
    "slope_estimate": "string",
    "handrail_present": "boolean",
    "surface_condition": "smooth|uneven|cracked|deteriorated",
    "obstruction_type": "temporary|permanent",
    "signage_type": "wheelchair|directional|warning"
  }
}
```

## Correctness Properties

*A property is a characteristic or behavior that should hold true across all valid executions of a system—essentially, a formal statement about what the system should do. Properties serve as the bridge between human-readable specifications and machine-verifiable correctness guarantees.*

### Property 1: Comprehensive Feature Detection
*For any* valid public space image, the Image_Analyzer should detect all visible accessibility features (ramps, stairs, uneven surfaces, obstructions, accessibility signage) with appropriate confidence scores
**Validates: Requirements 1.1, 1.2, 1.3, 1.4, 1.5, 1.6, 1.7**

### Property 2: Accessibility Score Range Validation
*For any* feature detection result, the Accessibility_Assessor should generate a numerical score between 0 and 100 inclusive
**Validates: Requirements 2.1**

### Property 3: Feature Impact on Scoring
*For any* detected accessibility features, positive features (ramps, clear pathways, signage) should increase the score compared to baseline, while negative features (stairs only, obstructions, uneven surfaces) should decrease the score compared to baseline
**Validates: Requirements 2.2, 2.3**

### Property 4: Baseline Scoring Consistency
*For any* image with no clearly detectable accessibility features, the Accessibility_Assessor should assign a consistent neutral baseline score
**Validates: Requirements 2.4**

### Property 5: Multi-Analysis Consistency
*For any* set of multiple images of the same location, the accessibility scores should be consistent within a reasonable tolerance (±5 points)
**Validates: Requirements 2.5**

### Property 6: Score-to-Classification Mapping
*For any* accessibility score, the classification should be "Accessible" for scores 80-100, "Partially Accessible" for scores 40-79, and "Not Accessible" for scores 0-39
**Validates: Requirements 3.1, 3.2, 3.3**

### Property 7: Complete Result Structure
*For any* successful analysis, the result should include both numerical score and classification category, along with detected features list, confidence scores, and valid JSON format
**Validates: Requirements 3.4, 6.1, 6.2, 6.3, 6.4, 6.5**

### Property 8: Low Confidence Uncertainty Indication
*For any* analysis result with low overall confidence (< 0.6), the system should indicate uncertainty in the classification
**Validates: Requirements 3.5**

### Property 9: Location-Specific Feature Detection
*For any* image with specified location type (footpath, bus stop, railway station, government building), the system should detect features relevant to that specific location type and adapt analysis criteria accordingly
**Validates: Requirements 4.1, 4.2, 4.3, 4.4, 4.5**

### Property 10: Supported Image Format Processing
*For any* valid JPEG or PNG image within size limits, the AccessLens_AI should successfully process it for accessibility analysis
**Validates: Requirements 5.1, 5.2**

### Property 11: Invalid Input Error Handling
*For any* invalid input (oversized files, unsupported formats, corrupted images), the system should return appropriate descriptive error messages without crashing
**Validates: Requirements 5.3, 5.4, 5.5, 6.6, 8.1**

### Property 12: Processing Performance Bounds
*For any* single image analysis, the processing time should not exceed 30 seconds
**Validates: Requirements 7.1**

### Property 13: Concurrent Processing Stability
*For any* set of concurrent image processing requests, the system should maintain response times within acceptable bounds and process requests in FIFO order
**Validates: Requirements 7.2, 7.3**

### Property 14: Comprehensive Logging
*For any* processing operation or error condition, the system should generate appropriate log entries with sufficient detail for monitoring and debugging
**Validates: Requirements 7.5, 8.5**

### Property 15: System Failure Resilience
*For any* system failure condition (AI model inference failure, resource exhaustion), the system should return appropriate error messages and handle failures gracefully
**Validates: Requirements 8.3, 8.4**

## Error Handling

### Input Validation Errors
- **Invalid Image Format**: Return HTTP 400 with message "Unsupported image format. Please use JPEG or PNG."
- **File Size Exceeded**: Return HTTP 413 with message "Image file size exceeds maximum limit of 10MB."
- **Corrupted Image**: Return HTTP 400 with message "Image file is corrupted or unreadable."

### Processing Errors
- **AI Model Failure**: Return HTTP 500 with message "AI analysis temporarily unavailable. Please try again later."
- **Resource Exhaustion**: Return HTTP 503 with message "System is currently at capacity. Please try again later."
- **Timeout**: Return HTTP 408 with message "Analysis timed out. Please try with a smaller image."

### Network and Infrastructure Errors
- **Database Connection**: Return HTTP 500 with message "Unable to store results. Please try again later."
- **Storage Service**: Return HTTP 500 with message "Unable to process image storage. Please try again later."

### Error Response Format
All errors follow a consistent JSON structure:
```json
{
  "error": {
    "code": "ERROR_CODE",
    "message": "Human-readable error description",
    "timestamp": "2024-01-15T10:30:00Z",
    "request_id": "uuid"
  }
}
```

## Testing Strategy

### Dual Testing Approach

The AccessLens AI system requires both unit testing and property-based testing to ensure comprehensive coverage:

**Unit Tests** focus on:
- Specific examples of accessibility feature detection
- Edge cases in image processing (very small/large images, unusual formats)
- Integration points between microservices
- Error condition handling with specific invalid inputs
- API endpoint behavior with known inputs

**Property-Based Tests** focus on:
- Universal properties that hold across all valid inputs
- Comprehensive input coverage through randomization
- Correctness properties derived from requirements
- System behavior under various load conditions

### Property-Based Testing Configuration

- **Testing Framework**: Use Hypothesis (Python) or fast-check (JavaScript/TypeScript) for property-based testing
- **Test Iterations**: Minimum 100 iterations per property test to ensure statistical confidence
- **Test Data Generation**: 
  - Generate synthetic images with known accessibility features
  - Use image augmentation techniques for variety
  - Include edge cases in generators (poor lighting, unusual angles, partial occlusion)

### Property Test Tagging

Each property-based test must include a comment referencing its design document property:
```python
# Feature: accesslens-ai, Property 1: Comprehensive Feature Detection
def test_feature_detection_completeness(image_with_features):
    # Test implementation
```

### Test Categories

1. **Feature Detection Tests**
   - Property tests for each accessibility feature type
   - Unit tests for specific feature examples
   - Edge case tests for partially visible features

2. **Scoring Algorithm Tests**
   - Property tests for score calculation consistency
   - Unit tests for specific scoring scenarios
   - Edge case tests for extreme feature combinations

3. **Classification Tests**
   - Property tests for score-to-classification mapping
   - Unit tests for boundary conditions (scores of 39, 40, 79, 80)

4. **System Integration Tests**
   - End-to-end workflow tests
   - Performance tests under load
   - Error handling integration tests

5. **API Contract Tests**
   - Input validation tests
   - Response format verification
   - Error response consistency tests

The testing strategy ensures that both specific examples work correctly (unit tests) and that the system behaves correctly across all possible inputs (property tests), providing comprehensive validation of the AccessLens AI system's correctness and reliability.