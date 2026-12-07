# Exno.7-Develop a prompt-based application tailored to their personal needs, fostering creativity and practical problem-solving skills while leveraging the capabilities of large language models.

# Date:07-12-2026
# Register no: 212224040255
# Aim: To develop a prompt-based application using ChatGPT - To demonstrate how to create a prompt-based application to organize daily tasks, showing the progression from simple to more advanced prompt designs and their corresponding outputs.

## TOOLS REQUIRED

- ChatGPT or any Large Language Model
- Python 3.x
- VS Code / Google Colab
- Command-line interface or simple text interface

## INTRODUCTION

A Personal Productivity Assistant is an intelligent application that helps users manage their everyday activities efficiently. It understands instructions written in natural language and provides useful responses based on the user's requirements.

The application combines task organization, time management, wellness recommendations, and general question answering in a single assistant. It can also adjust its suggestions based on user feedback and changing preferences.

## CORE REQUIREMENTS

The application is designed with the following modules:

1. **Activity Organizer:** Accepts daily activities and classifies them according to category and importance.
2. **Deadline Tracker:** Identifies upcoming deadlines and reminds users about pending work.
3. **Time Planner:** Creates a balanced timetable based on available time.
4. **Wellness Advisor:** Provides suggestions for healthy habits, breaks, hydration, and physical activity.
5. **Knowledge Assistant:** Answers general questions and provides simple explanations.
6. **Preference Adapter:** Modifies future recommendations based on user feedback.

## PROMPT DESIGN AND IMPLEMENTATION

### Prompt 1 – Activity Organizer

**Input Prompt:**

"Act as an activity organizer. Classify the following activities into academic, personal, and project-related categories. Assign suitable priority levels and arrange them in a practical order."

**Sample Input:**
- Complete a programming assignment.
- Purchase project materials.
- Prepare for an internal examination.
- Organize study notes.

**Expected Output:**

| Activity | Category | Priority |
|---|---|---|
| Programming assignment | Academic | High |
| Project materials | Project | Medium |
| Internal examination | Academic | High |
| Organize study notes | Personal | Low |

### Prompt 2 – Intelligent Time Planner

**Input Prompt:**

"Create a realistic daily timetable for a student who has five pending activities and limited study hours. Include focused work sessions, short breaks, and sufficient rest."

**Sample Input:**

Available time: 4 hours  
Activities: Java practice, mathematics revision, project documentation, and seminar preparation.

**Expected Output:**

| Time | Activity |
|---|---|
| 1st Hour | Java programming |
| 2nd Hour | Mathematics revision |
| 10-minute break | Relaxation |
| 3rd Hour | Project documentation |
| 4th Hour | Seminar preparation |

### Prompt 3 – Deadline Management

**Input Prompt:**

"Act as a deadline management assistant. Examine the given deadlines, identify urgent activities, and suggest which task should be completed first."

**Sample Input:**
- Assignment submission – Tomorrow
- Project review – After 4 days
- Seminar presentation – Next week

**Expected Output:**

1. Complete the assignment first.
2. Prepare for the project review.
3. Start preparing the seminar presentation.

### Prompt 4 – Wellness Recommendation

**Input Prompt:**

"Act as a wellness advisor for a student who spends long hours studying. Suggest simple and practical habits to maintain physical comfort and mental freshness."

**Expected Output:**

- Drink water regularly throughout the day.
- Take short breaks between study sessions.
- Stretch or walk for a few minutes.
- Avoid continuous screen usage.
- Maintain a regular sleep schedule.

### Prompt 5 – General Knowledge Assistant

**Input Prompt:**

"Act as a simple knowledge assistant. Answer the user's question in easy English, explain difficult terms, and provide a practical example whenever necessary."

**Sample Input:**

"What is cloud computing?"

**Expected Output:**

Cloud computing is a technology that allows users to store data and access applications through the internet instead of depending only on their local computers.

**Example:** Google Drive allows users to store files online and access them from different devices.

### Prompt 6 – Adaptive Preference Assistant

**Input Prompt:**

"Analyze the user's feedback and adjust future recommendations according to their preferences. If the user prefers shorter study sessions, create a timetable with shorter sessions and more frequent breaks."

**Sample Input:**

User feedback: "I find long study sessions difficult. I prefer studying for 30 minutes followed by a short break."

**Expected Output:**

The assistant changes the timetable into 30-minute study sessions followed by short breaks.

## PROCEDURE

1. Identify the main requirements of the personal productivity assistant.
2. Divide the application into task management, scheduling, wellness, and general query modules.
3. Create separate prompts for each module.
4. Enter sample user instructions into the LLM.
5. Observe and evaluate the generated responses.
6. Simulate conversations through a command-line or text-based interface.
7. Collect user feedback about the generated recommendations.
8. Modify the prompts to improve the responses.
9. Test whether the assistant can adapt its suggestions to updated preferences.
    
## SAMPLE USER INTERACTION

**User:** I have an assignment, a project review, and an examination next week. Help me organize my work.

**Assistant:** Your activities can be organized based on urgency. Complete the nearest assignment deadline first, prepare for the examination regularly, and reserve time for the project review.

**User:** I prefer short study sessions.

**Assistant:** I will organize your study plan into shorter sessions with regular breaks.

**User:** Suggest a healthy habit during study time.

**Assistant:** Drink water regularly, stretch between sessions, and take a short walk to refresh yourself.

## EXPECTED OUTPUT

The developed application is expected to provide the following features:

| Module | Expected Function |
|---|---|
| Activity Organizer | Classifies and prioritizes daily activities |
| Deadline Tracker | Identifies upcoming deadlines |
| Time Planner | Creates a balanced timetable |
| Wellness Advisor | Suggests healthy daily habits |
| Knowledge Assistant | Answers general questions |
| Preference Adapter | Improves responses using feedback |

## ANALYSIS

The experiment demonstrates how prompt engineering can be used to develop different functions within a single productivity assistant.

- Clear prompts produce more relevant responses.
- Providing context helps the LLM understand user requirements.
- Specific instructions improve the quality of generated schedules.
- Feedback allows the assistant to adjust its recommendations.
- Combining multiple prompts creates a flexible application.

**Limitation:** An LLM can generate reminder schedules, but actual notifications, automatic alerts, and persistent preference storage require additional programming or external integrations.

## RESULT

A prompt-based Personal Productivity Assistant was designed successfully using an LLM. Different prompts were developed to manage activities, organize schedules, provide wellness suggestions, answer general queries, and adapt recommendations based on user feedback.



