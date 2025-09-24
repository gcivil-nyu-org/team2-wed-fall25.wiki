# Welcome to the team2-wed-fall25 wiki!

# Here is our context diagram- 

<img width="614" height="1195" alt="Aceprep context diagram " src="https://github.com/user-attachments/assets/2d7b9c06-ba5a-44ec-ba30-5b67c006b685" />

What this shows: How our three personas (Student, Moderator, Administrator) interact with CampusNest across the major epics.

Actors: Student, Moderator, Administrator
Inside the system (epics):

Student: Account Registration & Management; Housing — CRUD & Browse; Marketplace — CRUD & Browse; Rate & Review Users; In-app Messaging; Reports & Flags.

Admin/Moderator: User Management; User Authentication (.edu verification); Moderate Posts; Moderate Users.

Key takeaways

All student flows route through safe messaging and reporting to maintain trust.

Moderation is a closed loop: reports → review → action → reporter notified → audit trail.

Admin manages institution allowlist and privilege controls; mods handle day-to-day content hygiene. 


### Here is our Activity Diagram for Aceprep: 

## 1. Registration & Onboarding:

<img width="715" height="1268" alt="AcePrep_Activity_Registration (1)" src="https://github.com/user-attachments/assets/9b81b0e7-14f3-4601-bac7-c4304d3e8ca0" />

### 2. Admin Activity Diagram: 

<img width="1330" height="1597" alt="AcePrep_Activity_Admin (1)" src="https://github.com/user-attachments/assets/13feef48-c0f8-4e48-8877-c7546f6bd5f0" />

User Personas
SWE-NG (Software Engineer New Grad)  SWE-NGs are recent graduates pursuing software engineering roles. They may have strong academic knowledge but limited real-world experience. Their main goal is to quickly bridge the gap between what they’ve learned in school and the specific requirements of companies they are applying to. They need tailored technical prep, practice with behavioral questions, and company-specific problem sets. They also want community support to learn strategies from peers.
PM-NG (Product Manager New Grad)  PM new grads are early-career candidates seeking associate or junior PM roles. They often have academic exposure to product frameworks but lack real-world case experience. They want structured practice on behavioral and design questions, tailored company insights, and access to a community of other aspiring PMs where they can share and refine frameworks.
Administrator  Administrators are responsible for managing the AcePrep platform. They ensure smooth operations by moderating user activity, verifying authenticity of job-related prep material, and overseeing reported posts. They also maintain quality control over mock interview prompts, roadmaps, and peer forum discussions.

Epics & User Stories
Epic: Profile & Resume Integration
AcePrep allows users to upload resumes and link job descriptions so the system can highlight gaps, strengths, and matches against target roles.
	•	As a SWE-NG, I want to upload my resume so that AcePrep can highlight gaps and matches against a target job. 
	•	As a PM-NG, I want to upload my resume so that AcePrep can highlight gaps and matches against a target job. 



Epic: Account & Profile
This epic enables authentication, profile setup, and storing artifacts like resumes/LinkedIn for downstream personalization and evaluation.
	•	As a candidate, I want to sign up, sign in, and manage a profile that includes my resume and LinkedIn links so that AcePrep can generate personalized prep plans. 
	•	As a candidate, I want to upload, replace, and delete resume versions so that the system is aligned with my most current experience. 
	•	As a candidate, I want to view and edit profile attributes that influence prep plans and analytics on my readiness map. 

Epic: Mock Interview & Feedback System
Users can take timed or untimed mock interviews (technical, behavioral, or case-based) with instant AI feedback.
	•	As a SWE-NG, I want to take a timed mock interview so I can simulate real interview pressure. 
	•	As a PM-NG, I want to practice mock behavioral interviews so that I can prepare for HR and hiring manager rounds. 

Epic: Company-Specific Prep Material
AcePrep provides interview prep tailored to specific companies, including coding problems, behavioral frameworks, and case prompts.
	•	As a SWE-NG, I want to practice company-specific coding questions so I don’t waste time on irrelevant problems. 
	•	As a PM-NG, I want to practice company-specific product design prompts so I can simulate real interviews. 

Epic: Personalized Prep Roadmap
AcePrep generates dynamic study plans based on progress and weaknesses.
	•	As a SWE-NG, I want AcePrep to generate a roadmap so I know what to practice next. 
	•	As a PM-NG, I want AcePrep to give me a structured timeline of case prep, behavioral practice, and company-specific questions. 

Epic: Previous Experience Tester
AcePrep analyzes users’ work or project experience and generates role-relevant questions.
	•	As a SWE-NG, I want AcePrep to consider my internship or academic projects to generate realistic mock questions. 
	•	As a PM-NG, I want AcePrep to use my prior internships, coursework, or product experiences to tailor mock case studies. 

Epic: Automated Feedback & Rubrics
This epic provides instant, transparent feedback and explainable scores to address inconsistent or low-quality coaching.
	•	As a candidate, I want immediate, actionable feedback on answers with improvement suggestions tied to rubric dimensions. 
	•	As a candidate, I want rubric-based, explainable scores and exemplar responses so I can understand gaps and next steps. 
	•	As a candidate, I want linked follow-up drills based on weak rubric areas so I can close skill gaps faster.

Epic: Resume Alignment
This epic aligns resumes to role/company criteria with concrete suggestions for edits and phrasing improvements.
	•	As a candidate, I want role-specific and company-specific resume feedback that highlights gaps and suggests targeted rewrites. 
	•	As a candidate, I want to download an updated resume draft with recommended phrasing and structure changes for the chosen role. 

Epic: Collaboration & Forums
AcePrep fosters a peer community for knowledge sharing, frameworks, and support.
	•	As a SWE-NG, I want to discuss strategies with peers so I can learn different approaches. 
	•	As a PM-NG, I want to join PM-specific forums to share frameworks and case studies. 

Epic: Voice-Based Behavioral Interviews (MLP)
This epic simulates realistic spoken interviews with automated scoring.
	•	As a candidate, I want to run voice-based behavioral sessions with timed questions and get automated scoring plus tips. 
	•	As a candidate, I want to review transcripts and annotated feedback to refine delivery, structure, and STAR responses. 

Epic: Admin Moderation & Management
Admins ensure platform quality and security.
	•	As an Admin, I want to verify that uploaded resumes and shared prep material are appropriate and relevant. 
	•	As an Admin, I want to moderate discussions and remove spam or irrelevant posts. 
	•	As an Admin, I want to manage reported posts and take actions like hide, delete, or warn. 
	•	As an Admin, I want to ensure prep material for each company stays updated and accurate. 

Epic: Admin Content & Interview Material Management
Admins manage the AI prep material, company-specific content, and mock interview questions.
	•	As an Admin, I want to add, update, or remove company-specific coding questions and product prompts. 
	•	As an Admin, I want to ensure mock interview scripts reflect the latest interview trends. 
	•	As an Admin, I want to categorize prep material by role, experience level, and company. 
	•	As an Admin, I want to track which prep materials are most used and gather feedback from users for improvement. 



