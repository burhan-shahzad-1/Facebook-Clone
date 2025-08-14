Overview
This C++ program simulates a simplified version of Facebook, allowing users to create profiles, connect with friends, like pages, post updates, comment on posts, and share memories. The application demonstrates object-oriented programming concepts including inheritance, polymorphism, and dynamic memory management.

Features
Core Functionality
User Profiles: Create and manage user accounts with first and last names

Friends System: Add and view friends

Pages: Like and view pages

Posts: Create text posts with optional activities (feelings, thoughts, etc.)

Comments: Add comments to posts

Memories: Share and view memories from past posts

Timeline: View posts in chronological order

Likes: Track which users/pages liked each post

Advanced Features
Date System: Posts show relative timestamps (e.g., "1h", "2d")

Memory Sharing: Share posts from previous years as memories

Activity Tracking: Posts can include activities (e.g., "is feeling happy")

Search Functionality: Find users, pages, and posts by ID

Data Structure
Main Classes
User: Represents a Facebook user with friends, liked pages, and posts

Page: Represents a Facebook page that can be liked

Post: Base class for all posts with text, likes, and comments

Memory: Special post type that references older posts

Comment: User comments on posts

Activity: Additional post content (feelings, celebrations, etc.)

Date: Handles date-related functionality

Controller: Main application controller that manages all data

How It Works
Data Loading: The program loads initial data from text files:

Users.txt - User profiles

Pages.txt - Page information

FriendList.txt - Friend connections

post.txt - Posts data

comments.txt - Comments on posts

activity.txt - Post activities

Command Execution: The demo runs through a series of commands that simulate Facebook interactions:

Setting the current user

Viewing friends and liked pages

Viewing timelines and home feeds

Liking posts and viewing like lists

Adding comments

Sharing memories

Memory Management: The program uses custom memory management with helper functions for deallocating arrays.

Usage
Compilation: Compile with a C++ compiler supporting C++11 or later

text
g++ FacebookClone.cpp -o facebook
Execution: Run the compiled program

text
./facebook
Demo Flow: The program will automatically execute a demonstration sequence showing:

User profile setup

Social interactions (friends, pages)

Post viewing and interaction

Memory sharing functionality

File Structure
The program expects the following input files in the same directory:

User.txt

Pages.txt

FriendList.txt

post.txt

comments.txt

activity.txt

Technical Details
Memory Management: Uses custom deallocation templates for arrays

Polymorphism: Implements virtual functions for post types

Operator Overloading: Date class includes comparison operators

File I/O: Reads all initial data from text files

Search Functions: Efficiently locates users, pages, and posts by ID

Limitations
Currently uses hardcoded demo sequence rather than interactive input

Limited error handling for missing files or invalid data

Fixed array sizes for friend lists and liked pages

Simplified UI with console output only

Future Enhancements
Interactive command-line interface

Expanded error handling

Dynamic array sizing

Additional post types (photos, videos)

User authentication system

Persistent data storage

This implementation provides a solid foundation for a Facebook-like social network system demonstrating core OOP principles in C++.

