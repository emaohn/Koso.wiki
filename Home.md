# My App Name
[1-2 sentence description of the app]

Allows users to create and plan/manage any life "projects" of any size from school projects, personal projects, travel plans, time management, habit management, etc. 

## Audience
[Who cares/uses it? why?]

​People who either need or enjoy more planning for the daily and long-term things in a simpler way and offers all the resources necessary to manage their "projects" allowing them to plan more efficiently and have them easily accessible.

## Experience
A user opens the app... [complete this thought]
​See's all projects in order of last opened and perhaps favorited projects. Can either create new project, view existing ones, or edit. They can also switch to habit management tab or calendar

# Technical
## Models
[What data are we dealing with? What classes will we create for that data?]
​Project Abstract class?
 - last edited/viewed: Date
 - title: String
 - type: String
 - tasks: array

Travel Plan: Project
 - Destinations: [Destination]
 - packingList: PackingList

PackingList
 - containers: [String]
 - completed: Bool

PackingContainer
 - name: String
 - items[String]

Destination
 - name: String
 - things to do: [Activity]

Activity:
- name: String
- notes: String

DestinationPair
 - distanceBetween: Double
 - timeBetween: Double

Task
 - name: String
 - subtasks: [Task]
 - completed: Bool
 - due date: Date
 - 

Habit
 - name: String
 - 

Event:


## Views
[What custom views do we need to create? Include pictures of your prototypes/sketches!]
​
## Controllers
[What controllers will we need? What will they do?]

Project screen, habit tracker, calendar, settings, authentication things??​

## Other
[Any other frameworks / things we will need? Helpers? Services?]

probably...​

# Weekly Milestone
## Week 4 - Usable Build
[List of tasks needed to be complete before you can start user testing]
- Storyboard set up and connected to view controllers
- models and helper/service classes figured out
- firebase implemented
- be able to do all the basic features: create project, edit, delete, view, habits, calendar etc. 
​
## Week 5 - Finish Features
[List of tasks to complete the implementation of features]
- add specifics to project manager
- basic UI
- debugging
- convert habit stuff into graphs?
- make sure everything works perfectly
​
## Week 6 - Polish
[List of tasks needed to polish and ship to the app store]
- Launch screen
- screen shots
- prepare for shipping to app store --> look at what needs to be done etc.
- videos
- finalize UI
- debug if really necessary