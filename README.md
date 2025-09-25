# Decentralized E-Learning Platform

A blockchain-based e-learning platform built on Stacks using Clarity smart contracts, enabling decentralized course creation, enrollment, and certification.

## Features

### Core Functionality
- **Course Management**: Instructors can create and manage courses with content hashes, pricing, and prerequisites
- **Student Enrollment**: Students can enroll in courses and track their progress
- **Certification System**: Automated certificate generation upon course completion
- **Discussion Forums**: Course-specific discussion boards for student interaction
- **Achievement System**: Reward students with achievements for milestones
- **Rating System**: Students can rate courses and instructors

### User Profiles
- **Student Profiles**: Track completed courses, achievements, and learning preferences
- **Instructor Profiles**: Manage credentials, ratings, earnings, and course statistics
- **Progress Tracking**: Real-time monitoring of course completion status

### Financial Features
- **Course Payments**: STX-based payment system for course enrollment
- **Instructor Earnings**: Automated revenue distribution to course creators
- **Platform Fees**: Configurable platform fee structure (default 5%)
- **Earnings Withdrawal**: Instructors can withdraw their earned STX

## Smart Contract Structure

### Data Maps
- `courses`: Stores course information including title, price, content hash, and ratings
- `instructor-details`: Instructor profiles with credentials and earnings
- `enrollments`: Student-course enrollment records with progress tracking
- `student-profiles`: Student information and learning history
- `course-discussions`: Forum posts and discussions for each course

### Key Functions

#### Student Functions
- `create-student-profile`: Initialize student profile
- `update-student-preferences`: Set learning preferences
- `update-progress`: Track course completion progress
- `generate-certificate`: Issue completion certificates

#### Instructor Functions
- `create-course`: Create new courses with content and prerequisites
- `withdraw-earnings`: Withdraw earned STX from course sales

#### Discussion Functions
- `create-discussion-post`: Post in course forums
- `upvote-post`: Upvote discussion posts

#### Admin Functions
- `set-platform-fee`: Adjust platform fee percentage
- `award-achievement`: Grant achievements to students

## Getting Started

### Prerequisites
- Stacks wallet
- STX tokens for transactions

### Deployment
Deploy the smart contract to the Stacks blockchain and interact with it through:
- Web interface (frontend application)
- Stacks CLI
- Compatible wallet applications

## Error Codes
- `u100`: Owner-only operation
- `u101`: Resource not found
- `u102`: Resource already exists
- `u103`: Unauthorized access
- `u104`: Invalid input parameters
- `u105`: Course inactive
- `u106`: Insufficient balance

## Architecture

This platform operates entirely on-chain, ensuring:
- **Transparency**: All transactions and course data are publicly verifiable
- **Decentralization**: No central authority controls the platform
- **Immutable Records**: Certificates and achievements cannot be altered
- **Direct Payments**: Instructors receive payments without intermediaries

## License

Open source - details to be specified