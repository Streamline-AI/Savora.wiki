# High-Level Context Diagram

## Examples:
[SWE Team Restaurant Advisor Context Diagram](https://github.com/gcivil-nyu-org/nyc-accessible-restaurant-advisor/wiki/High-Level-Analysis) 
![Context_Diagram drawio](https://github.com/user-attachments/assets/835ec07d-e41f-4c21-b920-59b3d2afdf19)

# User Personas

## Format:
```md
## {Persona Title}
{A brief description about the Persona and their what?, when?, how?, where?, goals/pain points, and all activities they can perform on the platform.}
```

## Examples:
## Solo Traveler
In our website, a solo traveler is a person that is commuting alone, often through unfamiliar or high-risk areas. They are highly focused on ensuring their safety during commutes, especially at night, and seek reliable ways to feel more secure. The Solo Traveler would set up their RoutePals profile, customizing it with their personal safety preferences, such as preferred routes, notification settings, and their interest in group travel or one-on-one travel companions. When planning a trip, the Solo Traveler would enter the origin and destination details in the website and they have the ability to request to connect with other travelers going the same way, creating an opportunity to share their journey and increase safety. The Solo Traveler can view safety tips, real-time route suggestions, and crime reports about potential dangers in their area. During a trip, if the Solo Traveler needs to adjust their route (perhaps due to a detour or a change in destination), they can update their travel plans. A Solo Traveler can join various groups on the platform, which can be used to communicate with other users and plan group events. 

## Safety Companion
Safety Companions can register and manage their profiles on our web-based application, with options to edit personal details or reset their passwords. For convenience, they may also choose to log in using Single Sign-On (SSO). By opting to share their location, Safety Companions make themselves visible to nearby solo travelers, who can then send invitations to join them on their trips. Safety Companions have the ability to review and respond to these invitations, as well as engage in chat with solo travelers to coordinate details. Once a trip commences, Family Tracker and Emergency Support personas can track the location of Safety Companions in real-time, enhancing safety throughout the journey. Safety Companions also have access to route suggestions and navigation tools. For those logging in with SSO, additional services such as campus safe rides are available. In case of emergencies or dangerous situations, Safety Companions can activate a panic button to immediately alert emergency services and ensure a rapid response.

## Administrator
The administrator is responsible for verifying the identity of travelers by reviewing supporting documentation, such as passports or government-issued IDs, submitted by the users. This ensures the safety and authenticity of the user base. Additionally, the administrator must verify the authenticity of emergency support user accounts, such as 911 responders, by reviewing their credentials and documentation. This step is crucial to ensure the reliability and trustworthiness of external emergency support. The administrator also manages user accounts by creating and removing accounts as needed. They are updated with accounts that users have reported and take appropriate action on these reported accounts to maintain a safe and secure environment.



# Epics

## Format:
```md
## {Epic Name} - {Types of Personas (aka users) that are linked to this Epic}
{Short description about what [a type of Persona] can do with this epic}
- {As a [a type of Persona], I want [goal] so that [benefit]}
- {As a [a type of Persona], I want [goal] so that [benefit]}
- {As a [a type of Persona], I want [goal] so that [benefit]}
```

## Examples:
[User Story Modeling Guide](https://www.romanpichler.com/blog/user-story-modelling/)
## Manage Routes - Solo Traveler, Safety Companion
Solo Travelers, if they join through a university, can request a campus safe ride for secure on-campus travel, particularly during late-night hours. They can also delete their travel plans when no longer needed and share their live location with Safety Companions, allowing them to monitor their whereabouts and ensure safety during the trip.
- As a university-affiliated Solo Traveler, I want to request a campus safe ride through the app so that I can travel safely on campus, especially during late-night hours.
- As a Solo Traveler, I want to be able to delete travel plans.
- As a Solo Traveler, I want to share my live location with my travel companions such as my Safety Companions so that they can track my whereabouts and ensure my safety during my trip.

Safety Companions can manage their route activities on our platform by sharing their location, which helps nearby solo travelers connect with them. They can view route suggestions and receive navigation assistance, including safety tips and crime reports when passing through high crime areas. Safety Companions also have the option to unassign themselves from trips to manage their availability effectively.
- As a Safety Companion, I want to share my location, so that nearby solo travelers can find me and request my companionship.
- As a Safety Companion, I want to view route suggestions and navigation to ensure I take the safest and most efficient paths.
- As a Safety Companion, I want to receive safety tips and crime reports when passing through high crime areas, so I can be better prepared and inform solo travelers accordingly.
- As a Safety Companion, I want the ability to unassign myself as a companion from a trip, so I can manage my availability and commitments effectively.


## User Authentication - Administrator
As part of their profile, travelers have the option to verify their identity by providing supporting documentation, which is then reviewed by the administrator.
- As an administrator, I want to verify the user’s real identity by reviewing supporting documentation so that I can maintain the safety of the users.
- As an administrator, I want to create and verify the authenticity of emergency support user accounts, such as 911 responders, so that I can ensure the reliability of external emergency support.


## User Management - Administrator
- As an administrator, I want to be updated with accounts that the users have reported.
- As an administrator, I want to manage user accounts by removing and creating accounts as needed so that I can ensure proper account management.
- As an administrator, I want to be able to take appropriate action on the reported accounts.