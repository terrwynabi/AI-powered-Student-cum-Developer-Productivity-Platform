AI-Powered Dual-Mode Learning & Developer Platform — Design Document
1. Design Goal

The goal of this system is to build a practical AI-powered platform that improves programming learning and developer productivity while ensuring users actively think instead of depending on AI for full solutions.

The system is designed to:

• Help students learn programming through guided problem solving.
• Help developers understand and improve code faster.
• Prevent passive copying and AI over-reliance.
• Track learning behavior and improvement over time.
• Provide measurable skill growth using simple analytics.

The design focuses on implementation feasibility, modular components, and efficient deployment.

The platform supports two working modes:

Student Mode → Guided learning and skill development

Developer Mode → Code understanding and improvement assistance

Both modes share the same backend infrastructure and AI services.

2. Key Design Principles
2.1 Guided Learning Over Direct Answers

The AI should not generate complete solutions for coding problems. Instead, it provides hints, explanations, and debugging help. This ensures skill development rather than shortcut usage.

2.2 Implementation Simplicity

The system uses simple and modular components that can be built independently. Each module (IDE, AI assistant, evaluation engine, analytics) can be developed and tested separately.

2.3 Behavior-Based Personalization

Instead of evaluating only final results, the system tracks:

• attempts
• errors
• hint usage
• question types
• improvement trends

This data is used for recommendations and progress tracking.

2.4 Restriction-Driven Learning

The system enforces learning using design constraints:

• copy–paste detection
• limited hint depth
• step-based assistance

These restrictions encourage independent reasoning.

2.5 Shared Infrastructure for Both Modes

Student Mode and Developer Mode use the same:

• authentication system
• AI services
• code execution engine
• data storage

This reduces development effort and improves maintainability.

2.6 Fast Feedback Loop

Users receive immediate feedback on:

• code execution
• errors
• performance
• progress

Quick feedback improves engagement and learning efficiency.

3. System Architecture (Implementation-Oriented)

The platform follows a layered architecture with clearly separated components to allow parallel development and easy deployment.

Client (Browser UI)
      ↓
Backend API Server
      ↓
Core Services Layer
      ↓
Database + Code Execution Environment
3.1 Client Layer (Frontend)

The client is a web-based interface that interacts with backend APIs.

Responsibilities

• User login and session handling
• Web-based IDE interface
• Chat-based AI interaction panel
• Dashboard visualization
• Code submission
• Display of evaluation results
• Developer code upload interface

Implementation Details

• Single-page web application
• Embedded code editor component
• HTTP requests to backend APIs

Main UI Components

• Student dashboard
• Developer dashboard
• Code editor
• AI chat panel
• Progress charts
• Leaderboards

The frontend contains no business logic. All evaluation and AI processing happen on the backend.

3.2 Backend API Layer

The backend acts as the central controller of the system.

Responsibilities

• Authentication and authorization
• Request validation
• Code submission handling
• Evaluation logic
• Progress tracking
• AI service communication
• Data storage operations

Core Modules

• User Management Service
• Problem Management Service
• Evaluation Engine
• Progress Tracking Service
• AI Interaction Controller
• Developer Analysis Service

Each module exposes API endpoints and communicates internally.

3.3 AI Service Layer

This layer provides intelligence to both modes.

Functions

• Concept explanation generation
• Hint generation
• Code error explanation
• Question intent detection
• Code summarization
• Recommendation generation

Implementation Approach

• Prompt-based AI interaction
• Request filtering to block full solution generation
• Response post-processing to ensure answer constraints
• Interaction logs stored for behavior analysis
• AI layer is stateless (context passed per request)

3.4 Evaluation Engine

This module evaluates student code.

Execution Flow

• Receive code submission
• Send code to execution environment
• Run predefined test cases
• Capture output and runtime behavior
• Generate score and feedback
• Update user progress

Evaluation Parameters

• test case success rate
• number of attempts
• time taken
• improvement trend

3.5 Code Execution Environment

User code runs in an isolated environment.

Responsibilities

• Compile and execute programs
• Limit execution time and memory
• Prevent malicious code execution
• Return execution results

Implementation Options

• Container-based sandbox
• Restricted runtime environment
• Asynchronous execution

3.6 Data Storage Layer

Stores persistent system data.

Stored Data

• user profiles
• learning history
• code submissions
• progress metrics
• points and badges
• problem metadata
• AI interaction logs

The database supports analytics queries for progress tracking and recommendations.

3.7 Developer Analysis Pipeline (Developer Mode)
Flow

• User uploads code or project
• Backend extracts files
• AI generates summary and analysis
• System stores results
• Suggestions displayed to user

The pipeline processes code independently from student evaluation.

4. Unique Learning Flow (Student Mode)

The learning process is designed to encourage thinking instead of solution consumption.

4.1 Step-Based Learning Pipeline
Problem Selection
      ↓
User Attempts Solution
      ↓
System Detects Stuck State
      ↓
AI Provides Progressive Hints
      ↓
User Revises Solution
      ↓
Evaluation + Feedback
      ↓
Behavior Tracking + Recommendation
4.2 Stuck-State Detection (Unique Feature)

The system detects when a user is struggling based on:

• repeated failed submissions
• long inactivity in editor
• repeated syntax errors
• excessive hint usage

When detected, the system automatically suggests:

• concept explanation
• smaller sub-problems
• targeted hints

This creates proactive learning support.

4.3 Progressive Hint Levels

Hints are delivered in stages:

• Concept reminder
• Logic direction
• Partial approach
• Error explanation

Full solutions are never generated.

4.4 Learning Behavior Tracking

The system records:

• number of attempts
• hint usage frequency
• error patterns
• learning speed

This data influences:

• next problem recommendation
• difficulty level
• progress score

4.5 Reflection Feedback

After solving a problem, the system asks:

• what strategy they used
• what difficulty they faced

This improves behavioral analysis and reinforces learning.

4.6 Learning Accountability Score (Unique Feature)

The platform generates a Learning Accountability Score based on:

• how many attempts the user made
• how much AI help was used
• type of hints requested
• improvement between attempts
• time spent thinking vs asking AI
• reflection answers after solving

This score shows whether the user is:

• independently solving problems
• overusing AI
• improving logically over time

This reinforces responsible AI usage and tracks genuine skill development.

5. Technology Stack
Component	      Technology Used	                                 Purpose
Frontend	      React / HTML, CSS, JavaScript	                 Build user interface and dashboards
Code Editor	      Monaco Editor	                                 Web-based programming IDE
Backend Server	      Node.js (Express) / Python (FastAPI)	         Handle APIs, logic, and data processing
Authentication	      JWT (JSON Web Token)	                         User login and session management
AI Integration	      LLM API (prompt-based)	                         Concept explanation, hints, code analysis
Code Execution	      Docker / Sandbox Environment	                 Secure code compilation and execution
Database	      PostgreSQL / MongoDB	                         Store users, progress, submissions, logs
API Communication     REST APIs (HTTP/JSON)	                         Communication between frontend and backend
Data Visualization    Chart.js	                                         Progress charts and analytics display
Deployment	      AWS / GCP / Azure	                                 Cloud hosting and scaling

6. (Recommended Addition) Feasibility & Uniqueness

You can add this section after the tech stack if judges expect it.

Feasibility

• Uses existing technologies (LLM APIs, containers, web stack)
• Modular architecture enables independent development
• Shared infrastructure reduces system complexity
• Cloud deployment ensures scalability

Uniqueness

• Stuck-state detection instead of user-triggered help
• Progressive hint system with solution restriction
• Learning Accountability Score measuring thinking behavior
• Behavior-based personalization beyond test results
• Dual-mode platform for both students and developers