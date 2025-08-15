# cadence-interview-task 
**You can preview the task by clicking this link** => https://cadencetask.ccbp.tech/

                                            *Develop an Interactive Quiz App**
**Objective:** Build a dynamic and responsive quiz application where users can answer multiple choice and true/false questions, see their score at the end, and experience smooth UI interactions powered by Bootstrap and JavaScript. 

**Tech Stack:**
    
    1. HTML5 – Structure of the Quiz Content
    2. Css3 and Bootstrap 5: Responsive layout, UI styling, and modals
    3. JS(ES6+) – App logic, question rendering, score tracking and timer.

**Features:** 
    
    1. Start screen 
        a. On Page load show a Bootstrap modal with a “Start Quiz” button 
        b. Modal includes a brief description of the quiz and rules. 
    2. Dynamic Question Rendering 
        a. Render one question at a time dynamically using JS 
        b. Highlight selected option and lock further changes until next question is shown. 
        c. Show an alert message to user if no option is selected. When user submit the question 
    3. Timer Per question 
        a. Add a countdown timer for each question (e.g. 15 seconds) 
        b. Mark it as false/wrong answer if time runs out. 
        c. Display visual timer (clock or countdown) 
    4. Score tracking 
        a. Track correct answer using score variable. 
        b. Provide instant feedback after each answer (green for correct answer and red for wrong for highlight) 
    5. Quiz End Screen 
        a. Show the final score inside a Bootstrap modal 
        b. Include a message like “Congrats” or try again. 
        c. Option to restart the quiz (Max 2 limit) 
    6. Responsive layout with Bootstrap 
        a. Use Bootstrap 5 Grid and components for a clean layout  
          i. Cards for question blocks 
          ii. Bootstrap buttons for answer question 
          iii. Modals for start and end screens
