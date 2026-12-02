# Media Streaming Service Database

A relational database design and implementation project for a media streaming platform, developed using PostgreSQL as part of the Databases course (Fall 2024).

## Project Overview

This project focuses on designing and implementing a relational database for a media streaming service similar to popular streaming platforms.

The database manages user accounts, subscriptions, payment records, movies, TV series, episodes, production companies, media contributors, user ratings, comments, and personalized watchlists.

The project was completed in two phases, progressing from conceptual database modeling to relational schema design, normalization, and SQL implementation.

## Project Objectives

The main objectives of this project include:

- Analyzing the requirements of a media streaming platform.
- Identifying entities, attributes, relationships, and constraints.
- Designing EER and UML diagrams.
- Transforming the conceptual model into a relational database schema.
- Applying database normalization principles (1NF and 2NF).
- Implementing database tables and constraints using PostgreSQL.
- Writing and executing advanced SQL queries to retrieve meaningful information.

## Database Features

The database supports the following functionality:

- **User Management:** Storing user profiles and account information.
- **Subscription Management:** Maintaining subscription tiers, start dates, and expiration dates.
- **Payment Records:** Storing payment amounts, methods, and transaction dates.
- **Media Management:** Managing movies and TV series through a shared Media entity.
- **Episode Management:** Organizing episodes by season and episode number.
- **Production Companies:** Storing company information and associations with media.
- **Media Contributors:** Managing talent information and their relationships with media.
- **Ratings and Comments:** Allowing users to rate media and submit multiple comments.
- **Watch Later Lists:** Maintaining separate watchlists for movies and series episodes.
- **Storage Management:** Recording server and file path information for movies and episodes.

## Database Design

The relational schema consists of the following main tables:

| Table | Description |
|---|---|
| User | User account information |
| Media | Shared attributes of movies and series |
| Movie | Movie-specific information |
| Series | Series-specific information |
| Episode | Individual episodes of a series |
| Talent | Media contributor information |
| ProductionCompany | Production company details |
| Subscription | User subscription records |
| Payment | Subscription payment information |
| StorageLocation | Media file storage information |
| Comment | User comments on media |
| Rate | User ratings for media |
| MovieToWatch | Movies saved for later |
| EpisodeToWatch | Episodes saved for later |
| Produce | Producer-media relationships |
| PlaysIn | Talent-media relationships |

The design uses primary keys, foreign keys, composite keys, unique constraints, and check constraints to represent relationships and maintain data integrity.

## Project Phases

### Phase 1 – Requirements Analysis and Conceptual Design

The first phase focused on understanding the system requirements and developing its conceptual database model.

Main deliverables:

- Requirements analysis and identification of entities and attributes.
- Identification of relationships and cardinalities.
- Enhanced Entity-Relationship (EER) diagram.
- UML diagram.
- Initial conceptual database design.

### Phase 2 – Relational Design and SQL Implementation

The second phase focused on converting the conceptual design into a relational database and implementing it using PostgreSQL.

Main deliverables:

- Mapping EER entities and relationships into relational tables.
- Schema refinement and normalization.
- Verification of First Normal Form (1NF) and Second Normal Form (2NF).
- SQL table creation and constraint definitions.
- Execution and evaluation of advanced SQL queries.

## Advanced SQL Queries

The project includes several SQL queries demonstrating relational database operations and data analysis, including:

1. Identifying users who have both movies and episodes in their Watch Later lists.
2. Finding media contributors associated with the highest number of projects.
3. Identifying users with overlapping movies in their Watch Later lists.
4. Counting comments for each movie and ranking movies by comment count.
5. Ranking users based on their activity, using ratings and comments.
6. Finding the longest movie in each user's Watch Later list.

These queries demonstrate the use of:

- Multiple JOIN operations
- Subqueries and correlated subqueries
- EXISTS
- Aggregate functions
- GROUP BY and HAVING
- ORDER BY
- DISTINCT
- Filtering and ranking

## Technologies and Concepts

- **Database Management System:** PostgreSQL
- **Query Language:** SQL
- **Database Modeling:** EER and UML
- **Database Design:** Relational Schema Design
- **Normalization:** 1NF and 2NF
- **Database Constraints:** Primary Keys, Foreign Keys, UNIQUE and CHECK Constraints

## Project Materials

The repository includes the original assignment specifications and the submitted project deliverables:

- Phase 1 Assignment Document
- Phase 2 Assignment Document
- Phase 1 Project Report
- Phase 2 Project Report
- SQL Table Creation Queries
- Relational Schema

The reports also include database diagrams, implementation details, SQL queries, and screenshots of query execution results.

## Academic Information

- **Course:** Databases
- **Semester:** Fall 2024
- **Database System:** PostgreSQL
- **Project Type:** Academic Final Project

---

*Note: All user records and credentials shown in the database screenshots are fictional sample data created for academic demonstration purposes.*
