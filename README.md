 GrowthMap  Health Tracking Smart Contract

A Clarity smart contract for the Stacks blockchain that provides a comprehensive health tracking dashboard combining growth measurements, nutrition logging, and development milestones.

 Overview

GrowthMap enables users to record and track three key health dimensions:
 Growth Tracking: Log height and weight measurements with dates
 Nutrition Logging: Track food intake with detailed macronutrient information (calories, protein, carbs, fats)
 Development Milestones: Record personal achievement milestones with descriptions and dates

 Features

 User Management: Register users and maintain user profiles onchain
 Data Validation: All inputs validated for nonempty strings and positive values before storage
 Error Handling: Comprehensive error codes for authentication, validation, and state management
 ReadOnly Functions: Secure data retrieval without state modifications
 Counter Management: Automatic ID generation for all record types

 Contract Specifications

 Data Structures

Users Map
 Principalbased user identification
 User name (0100 ASCII characters)
 Creation and update timestamps

Growth Records
 Height (uint in centimeters)
 Weight (uint in kilograms)
 Measurement date
 Record creation timestamp

Nutrition Logs
 Food item name (0150 ASCII characters)
 Calories, protein, carbs, fats (all in uint)
 Log date
 Creation timestamp

Development Milestones
 Milestone name (0150 ASCII characters)
 Description (0500 ASCII characters)
 Achievement date
 Creation timestamp

 Public Functions

clarity
(registeruser (name (stringascii 100))) > (response uint error)
(loggrowthmeasurement (height uint) (weight uint) (measurementdate uint)) > (response uint error)
(lognutrition (fooditem (stringascii 150)) (calories uint) (protein uint) (carbs uint) (fats uint) (logdate uint)) > (response uint error)
(recordmilestone (name (stringascii 150)) (description (stringascii 500)) (achieveddate uint)) > (response uint error)


 Error Codes

 ERRUNAUTHORIZED (u100): User not authorized to perform action
 ERRNOTFOUND (u101): User or record not found
 ERRINVALIDINPUT (u102): Input values invalid (negative or zero when positive required)
 ERREMPTYSTRING (u103): String input is empty
 ERRALREADYEXISTS (u104): User already registered


 Development

 Prerequisites

 Clarinet CLI installed
 Stacks development environment


 Running Tests

shellscript
clarinet check
clarinet test


 Validation Highlights

All public functions include comprehensive input validation:

 Empty string checks on all text inputs
 Positive value checks on all numeric measurements
 User existence verification before recording data
 Duplicate registration prevention


 Future Enhancements

 Advanced analytics and trend analysis
 Social features for health challenges
 Integration with offchain health APIs
 Configurable thresholds and targets
 Multiuser household tracking


 Licensed by MIT