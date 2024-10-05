Mindjoy Workspace Component Wiki

Overview

The Mindjoy Workspace Component is designed to provide educators with a comprehensive, personalized workspace. The workspace includes dynamic greeting messages, calendar integrations, upcoming courses, marking reviews, Pomodoro timer functionality, pinned AI agents, a voice-enabled AI assistant, a dynamic personal goal tracker, a daily mood tracker, and insights for planning classes. The layout is responsive, customizable, and easy to use for educators looking to streamline their daily teaching activities.

Scope Project

Objective

The objective of the Mindjoy Workspace Component is to create a Mindjoy agent that helps educators manage their workspace, teaching, and learning activities for their university classes and modules.

Result 1

Educators can manage their time effectively with tools like Pomodoro Timer, Calendar Integration, and Dynamic Personal Goal Tracker.

Result 2

Educators can easily access and customize their workspace, utilizing features like Edit Mode, Pinned AI Agents, and Workspace Settings.

Result 3

Educators can gain insights from past classes and emotional tracking to improve both personal well-being and teaching performance.

Features

1. Dynamic Greeting

Scope

Provides personalized greetings to create a welcoming workspace atmosphere.

Result 1: Users receive an accurate greeting based on the current time of day.

Result 2: The greeting is automatically updated every minute.

Result 3: Enhances a sense of connection and personalization in the workspace.

2. AI Assistant Input Bar

Scope

An interactive input bar for communicating with an AI assistant.

Result 1: Users can ask questions or request help via text or voice input.

Result 2: Provides quick access to favorite AI agents for seamless interaction.

Result 3: Supports voice commands through Web Audio API (to be implemented).

3. Pinned AI Agents

Scope

Displays favorite AI agents for easy access.

Result 1: Users can pin and access their favorite AI agents quickly.

Result 2: Intuitive dialog interface for adding, removing, or editing pinned agents.

Result 3: Users can easily manage pinned AI agents by specifying their name and URL.

4. Calendar Card

Scope

Provides a complete schedule view by integrating with Google Calendar or other services.

Result 1: Users can see upcoming events at a glance.

Result 2: Timetabling functionality improves time management.

Result 3: Supports multiple calendar integrations for increased flexibility.

5. Pomodoro Timer

Scope

A productivity timer to help educators stay focused and manage time efficiently.

Result 1: Users can start, pause, and reset the timer to manage work sessions.

Result 2: Improves focus by dividing tasks into intervals.

Result 3: Takes up one-third of the top row to maintain an optimal layout.

6. Upcoming Courses

Scope

Displays the list of courses the user will teach on a given day.

Result 1: Provides an overview of daily teaching responsibilities.

Result 2: Scrollable content for better user experience.

Result 3: Helps educators keep track of upcoming lessons and schedules.

7. Marking Review Card

Scope

Helps educators manage their marking workload.

Result 1: Displays the number of items pending review.

Result 2: Organizes modules to review effectively.

Result 3: Keeps educators on track with their marking tasks.

8. Dynamic Personal Goal Tracker

Scope

Combines elements of habit tracking and OKRs to support personal growth.

Result 1: Users can set personal goals, define timelines, and track progress.

Result 2: Combines habit tracking with objective-setting for flexible goal management.

Result 3: Daily or weekly check-ins keep users engaged and progressing towards meaningful goals.

9. How Are You Feeling Card

Scope

A daily mood tracker and journal entry prompt.

Result 1: Users can log their emotions daily by selecting from various options.

Result 2: Journal prompts allow users to explore and document their feelings.

Result 3: AI assistant offers feedback on emotions and suggestions for managing them.

10. Edit Mode

Scope

Allows users to fully customize their workspace.

Result 1: Users can enter edit mode and rearrange cards as needed.

Result 2: Cards can be resized for a personalized workspace layout.

Result 3: Drag-and-drop functionality provides flexibility and ease of use.

11. Workspace Settings

Scope

Offers customizations for theme, fonts, and background colors.

Result 1: Users can switch between Light, Dark, or System themes.

Result 2: Font options include Sans-serif, Slab, and Rounded styles.

Result 3: Background colors are customizable for a personalized workspace feel.

12. Insights

Scope

Provides actionable insights into past classes.

Result 1: Shows data on attendance, engagement, and key learning outcomes.

Result 2: Helps educators identify areas for improvement.

Result 3: Suggests topics for upcoming lessons based on past performance.

Technical Details

Technologies Used

React: The component is built using React with a functional approach.

Shadcn/UI and Tailwind CSS: Provides styling for UI components to ensure consistency and responsiveness.

React Beautiful DnD: For drag-and-drop functionality, enabling users to rearrange cards as needed.

Lucide Icons: Used for visual cues such as mic recording, Pomodoro timer, calendar, and goal tracking.

Web Audio API: Used to implement voice recording functionality for the input bar (logic needs to be implemented separately).

State Management

React Hooks: Used to manage state, including timer countdown, greeting updates, and editing pinned AI agents.

Card Layout Management: The cards can be dragged and resized within the workspace, with their state stored and updated dynamically.

Google Calendar Integration

Placeholder data is used in the current version. Google Calendar integration is planned, which will require setting up a webhook and obtaining the necessary API credentials to fetch events.

Future versions will support integration with other calendar services for increased flexibility.

Responsive Design

The workspace layout is fully responsive, using Tailwind CSS utility classes.

The cards are organized in a grid layout that adjusts according to the screen size.1. 