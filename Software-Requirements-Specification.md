# Software Requirements Specification

## Introduction

In competitive gaming, post-match analysis is often limited to video replays (VODs), which lack objective spatial data. Professional teams and analysts need a way to visualize positioning, rotations, and map control through coordinate-based data to identify patterns that are invisible to the naked eye.
Vantage Point will ingest game coordinate data, process spatial relationships, and provide a dashboard for analysing player positioning and team density over the course of a match.

## User Stories & Characteristics
### User Characteristics

The system has been set up to allow for three different kinds of users:
    1. Players: A general user who will use the system to get feedback on League of Legends game-play for themselves and their team mates
    2. Admins: 
    3. Super Admin: The owner of the system with full control over the other users and data hosted on the service.

### User Stories
    1. View match history
        1.1. As a player, I want to have easy access to all my previous matches so that I can see changes over time.
    2. View match details
        2.1. As a player, I want to access my previous matches and their statistics so that I can learn from them.
    3. View match replay
        3.1. As a player, I want a frame by frame replay of my match so that I can see matches as a whole.
    4. Get match overview recommendations
        4.1. As a player, I want personalized game-play recommendations so that I can improve my skills.
    5. Get match replay recommendations
        5.1. As a player, I want frame by frame analysis and recommendations on match replays so that I can see when and where mistakes happened.
    6. Player evaluation
        6.1. As a player, I want a breakdown of my recent performance so that I can see and better understand my current skill level.
    7. Manage users
        7.1. As a super admin, I want to have control over user profiles and their roles so that I can assign admins and remove problematic/inactive profiles.
    8. Manage data
        8.1. As an admin, I want to manage match and asset data in the system, so that I can add, remove, or reload assets and data as needed.
    9. Error management
        9.1. As an admin, I want to see any error log produced by the system so that these errors can be reviewed and repaired
    10. Register and Login
        10.1. As a user, I want to be able to make and log in to a secure and safe profile, so that I can have access to the system without concerns for integrity and security of my data 

## Use Cases

    1. Nudvwib

## Functional and Non-Functional Requirements
### Functional Requirements

    1. Front-end Layer
        FR 1.1. Match History Dashboard
            FR 1.1.1. A  centralized interface displaying recent matches with basic stat summaries serving as the entry point for deeper analysis.
        FR 1.2. Match Detail View
            FR 1.2.1. 
        FR 1.3. Match Replay Views
            FR 1.3.1. Spatial Tracking Engine: Process (x,y) coordinate data to display events from a match frame by frame.
            FR 1.3.2. Interactive Map Rendering: Create dynamic overlays of game maps with plotable data points for visual clarity.
        FR 1.4. User Profile
        FR 1.5. Admin Pages
    2. Machine Learning and Data Processing Layer
        FR 2.1. KNN Map Movement recommendation
            FR 2.1.1. Overlay user positioning data against “ideal” benchmarks from high-ranking professional matches, providing aspirational targets.
        FR 2.2. Random-Forest Match Recommendations
            FR 2.2.1. Static Match Recommendations: Give player recommendations for character choice and team roles based on overall play-style and match performance.
            FR 2.2.2. Match Timeline Recommendations: Give players frame-by-frame recommendations from skill upgrades and item purchases, based on player statistics and match data at that frame.
    3. API and Backend Layer
        FR 3.1. Automated and Manual Data Ingestion
            FR 3.1.1. Integration with Riot’s Match-v5 API to fetch comprehensive match histories and timelines, enabling complete and accurate datasets for analysis.
            FR 3.1.2. Admin users are able to manually upload assets and match data to the system.
        FR 3.2. Database System
            FR 3.2.1. 
        FR 3.3. User Authentication and Profiles
            FR 3.3.1. Secure login with user profiles linked to their Riot Games Ids, ensuring personalized data access and analysis.

### Non-Functional Requirements
#### Quality Requirements

    1. Performance
    2. Scalability
    3. Security
    4. Reliability
    5. Maintainability
    6. Usability
    7. Availability

## Domain model




      