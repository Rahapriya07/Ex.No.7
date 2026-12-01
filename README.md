# Ex.No.7 – Develop a Prompt-Based Application Tailored to Personal Needs

**Date:** 01-12-2026

**Register No.:** 212224240124

## Aim

To develop a prompt-based application using ChatGPT to organize daily tasks, manage study schedules, set reminders, and improve personal productivity by progressing from simple to advanced prompt designs and evaluating their corresponding outputs.

## AI Tools Required

- ChatGPT
- Python (Optional)
- VS Code / Jupyter Notebook

## Explanation

A prompt-based application uses Large Language Models (LLMs) to perform tasks based on user instructions provided through natural language. Prompt engineering helps users communicate their requirements effectively and obtain relevant responses.

In this experiment, a **Personal Productivity Assistant for College Students** is developed using ChatGPT. The application helps students organize academic activities, manage assignments, plan study schedules, track deadlines, and receive personalized productivity suggestions.

Different prompting techniques are used to improve the assistant's responses, starting from simple instructions and progressing towards more detailed and context-aware prompts.

## Prompt Used

"Design a personal productivity assistant for college students that helps manage daily academic tasks, organize assignments, schedule study sessions, set reminders, and suggest productivity tips. The assistant should interact using natural language, organize tasks according to priority and deadlines, and provide personalized suggestions based on user preferences."

## Procedure

### Step 1 – Define the Core Requirements

The personal productivity assistant is designed with the following features:

1. **Daily Task Manager:** Accept and organize daily tasks based on priority and deadlines.
2. **Study Scheduler:** Create study schedules according to subjects and available time.
3. **Assignment Tracker:** Track assignment deadlines and pending academic activities.
4. **Reminder System:** Provide reminder suggestions for important tasks and upcoming deadlines.
5. **Productivity Suggestions:** Recommend effective study habits, breaks, and time-management techniques.

### Step 2 – Construct Prompts Using Different Prompt Designs

#### 1. Basic Prompt

**Prompt Used:**

"Create a daily task schedule for a college student who has classes, assignments, and exam preparation."

**Generated Output:**

A daily schedule for a college student can be organized as follows:

- 7:00 AM – Wake up and get ready.
- 9:00 AM – Attend college classes.
- 1:00 PM – Lunch break.
- 2:00 PM – Complete academic activities.
- 4:00 PM – Work on assignments.
- 6:00 PM – Revise subjects.
- 8:00 PM – Dinner and relaxation.
- 9:00 PM – Review completed tasks and prepare for the next day.

This schedule helps students balance academic activities and personal time.

#### 2. Role-Based Prompt

**Prompt Used:**

"Act as a professional productivity coach for college students. Help me organize my academic activities, prioritize assignments, plan study sessions, and manage deadlines. Provide a simple and practical daily schedule."

**Generated Output:**

As a productivity coach, I recommend organizing academic activities according to their importance and deadlines.

- Complete urgent assignments before starting less important tasks.
- Allocate dedicated time for exam preparation.
- Divide large assignments into smaller activities.
- Include short breaks between study sessions.
- Review pending tasks at the end of each day.

Following these steps can improve time management and reduce academic stress.

#### 3. Context-Based Prompt

**Prompt Used:**

"I am an undergraduate engineering student managing multiple subjects, programming practice, assignments, and upcoming assessments. I have limited time after college hours. Create a realistic daily study plan that balances academic work, coding practice, revision, and relaxation."

**Generated Output:**

A balanced daily study plan can help manage academic responsibilities effectively.

| Time | Activity |
|---|---|
| 5:00 PM – 5:30 PM | Rest and refresh |
| 5:30 PM – 6:30 PM | Assignment completion |
| 6:30 PM – 7:30 PM | Programming practice |
| 7:30 PM – 8:00 PM | Break and dinner |
| 8:00 PM – 9:00 PM | Subject revision |
| 9:00 PM – 9:30 PM | Review pending tasks |

This schedule provides dedicated time for programming, assignments, and academic revision.

#### 4. Constraint-Based Prompt

**Prompt Used:**

"Create a daily study schedule for a college student with the following constraints:

- Maximum study time of 4 hours after college.
- Include programming practice.
- Allocate time for assignment completion.
- Include subject revision.
- Provide short breaks.
- Avoid overlapping activities.
- Present the schedule in a table."

**Generated Output:**

| Time | Activity | Duration |
|---|---|---|
| 5:00 PM – 5:30 PM | Relaxation | 30 minutes |
| 5:30 PM – 6:30 PM | Assignments | 1 hour |
| 6:30 PM – 7:30 PM | Coding Practice | 1 hour |
| 7:30 PM – 8:00 PM | Break | 30 minutes |
| 8:00 PM – 9:00 PM | Subject Revision | 1 hour |
| 9:00 PM – 9:30 PM | Daily Planning | 30 minutes |

The schedule follows the given time constraints and includes all the requested activities.

#### 5. Advanced Personalized Prompt

**Prompt Used:**

"Act as an intelligent personal productivity assistant. Help me manage my academic and personal activities. Organize my tasks according to priority, identify approaching deadlines, create a realistic study schedule, and suggest improvements based on my preferences. If any important information is missing, ask questions before generating the schedule. Provide the final result in a structured table and include a short daily summary."

**Generated Output:**

**Personal Productivity Assistant – Daily Summary**

The assistant organizes activities based on urgency and importance.

| Task | Priority | Suggested Action |
|---|---|---|
| Complete assignment | High | Finish before the deadline |
| Practice Java programs | High | Solve two coding problems |
| Revise AI/ML concepts | Medium | Review important topics |
| Review class notes | Medium | Revise daily lecture content |
| Personal activities | Low | Complete during free time |

**Productivity Suggestions:**

- Complete high-priority tasks first.
- Divide lengthy assignments into smaller tasks.
- Maintain a consistent study routine.
- Take short breaks to improve concentration.
- Review pending activities before the end of the day.

### Step 3 – Simulate Natural User Interaction

The assistant can interact with users through natural-language instructions.

**Example 1 – Adding a Task**

User: "Add an assignment submission task for tomorrow."

Assistant: "Your assignment submission task has been added to the priority list. Make sure to complete it before the deadline."

**Example 2 – Creating a Study Schedule**

User: "Plan two hours for Java practice and one hour for exam revision."

Assistant: "Your study plan includes two hours of Java programming practice followed by one hour of exam revision."

**Example 3 – Checking Pending Tasks**

User: "What should I complete first today?"

Assistant: "Start with tasks that have approaching deadlines. Complete urgent assignments first, followed by coding practice and subject revision."

### Step 4 – Collect Feedback and Adapt Responses

The assistant can improve its suggestions based on user feedback and changing requirements.

**Prompt Used:**

"Based on my feedback that I prefer shorter study sessions and more frequent breaks, modify my existing daily schedule. Keep important assignments and programming practice as priorities."

**Generated Output:**

The revised schedule includes shorter study sessions with regular breaks.

| Activity | Duration |
|---|---|
| Assignment Work | 45 minutes |
| Short Break | 10 minutes |
| Programming Practice | 45 minutes |
| Short Break | 10 minutes |
| Subject Revision | 45 minutes |
| Daily Task Review | 15 minutes |

The updated schedule provides flexibility while maintaining academic priorities.

### Step 5 – Evaluate the Application

The personal productivity assistant is evaluated using the following criteria:

| Evaluation Criteria | Description |
|---|---|
| Accuracy | Correctly understands user instructions |
| Relevance | Provides suggestions related to user requirements |
| Personalization | Adapts responses based on preferences |
| Organization | Presents tasks in a structured manner |
| Usability | Easy to interact with using natural language |

### Step 6 – Analyze the Prompting Techniques

| Prompt Type | Main Purpose | Key Advantage |
|---|---|---|
| Basic Prompt | Generate a simple daily schedule | Quick and direct responses |
| Role-Based Prompt | Provide productivity guidance | More focused suggestions |
| Context-Based Prompt | Consider academic requirements | Relevant and realistic schedules |
| Constraint-Based Prompt | Follow specific time limitations | Structured and organized output |
| Advanced Personalized Prompt | Adapt to user preferences | More personalized assistance |

## Conclusion

In this experiment, a prompt-based personal productivity assistant was designed using ChatGPT to help college students organize daily activities, manage assignments, create study schedules, and improve time management.

Different prompt designs, including basic, role-based, context-based, constraint-based, and advanced personalized prompting, were applied to generate and evaluate responses.

The experiment demonstrated that providing clear instructions, relevant context, and specific constraints improves the quality and usefulness of AI-generated responses. It also showed how Large Language Models can be applied to solve everyday academic and personal productivity challenges.

## RESULT

The prompt-based personal productivity assistant was successfully designed using ChatGPT. Different prompt designs were tested to organize daily tasks, manage academic schedules, track assignments, and generate personalized productivity suggestions.
