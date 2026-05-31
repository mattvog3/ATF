# ATF
ATF exam practice

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>ServiceNow ATF Training Practice Exam</title>
    <style>
        body {
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            background-color: #f4f7f6;
            color: #333;
            line-height: 1.6;
            margin: 0;
            padding: 20px;
        }
        .container {
            max-width: 800px;
            background: #fff;
            margin: 0 auto;
            padding: 30px;
            border-radius: 8px;
            box-shadow: 0 4px 15px rgba(0,0,0,0.05);
        }
        h1 {
            color: #1d3557;
            text-align: center;
            margin-bottom: 5px;
        }
        .meta-info {
            text-align: center;
            color: #666;
            font-size: 0.95em;
            margin-bottom: 30px;
            border-bottom: 2px solid #eef2f3;
            padding-bottom: 15px;
        }
        .question-block {
            margin-bottom: 25px;
            padding: 15px;
            border-radius: 6px;
            background-color: #fafbfc;
            border-left: 4px solid #1d3557;
        }
        .question-text {
            font-weight: 600;
            font-size: 1.05em;
            margin-bottom: 10px;
        }
        .difficulty {
            font-size: 0.8em;
            font-weight: bold;
            text-transform: uppercase;
            padding: 2px 6px;
            border-radius: 3px;
            margin-left: 10px;
        }
        .easy { background-color: #d4edda; color: #155724; }
        .intermediate { background-color: #fff3cd; color: #856404; }
        .hard { background-color: #f8d7da; color: #721c24; }
        
        .options-list {
            list-style-type: none;
            padding: 0;
            margin: 0;
        }
        .options-list li {
            margin-bottom: 8px;
            padding: 8px 12px;
            border-radius: 4px;
            transition: background 0.2s;
        }
        .options-list li:hover {
            background-color: #f0f4f8;
        }
        label {
            display: block;
            cursor: pointer;
            width: 100%;
        }
        input[type="radio"] {
            margin-right: 10px;
        }
        .btn-submit {
            display: block;
            width: 100%;
            background-color: #1d3557;
            color: white;
            border: none;
            padding: 15px;
            font-size: 1.1em;
            font-weight: bold;
            border-radius: 6px;
            cursor: pointer;
            margin-top: 30px;
            transition: background 0.2s;
        }
        .btn-submit:hover {
            background-color: #457b9d;
        }
        #result-box {
            display: none;
            margin-top: 30px;
            padding: 20px;
            border-radius: 6px;
            text-align: center;
            font-size: 1.2em;
            font-weight: bold;
        }
        .pass { background-color: #d4edda; color: #155724; border: 1px solid #c3e6cb; }
        .fail { background-color: #f8d7da; color: #721c24; border: 1px solid #f5c6cb; }
        
        /* Feedback styles */
        .correct-choice { background-color: #d4edda !important; font-weight: bold; }
        .incorrect-choice { background-color: #f8d7da !important; text-decoration: line-through; }
    </style>
</head>
<body>

<div class="container">
    <h1>ServiceNow ATF Practice Exam</h1>
    <div class="meta-info">
        <strong>Total Questions:</strong> 20 | 
        <strong>Target Role:</strong> QA Tester | 
        <strong>Passing Score:</strong> 70% (14/20)
    </div>

    <form id="quiz-form" onsubmit="event.preventDefault(); gradeQuiz();">
        <div class="question-block" data-answer="B">
            <div class="question-text">1. Which module should a tester navigate to in the Application Navigator to create a new automated test?<span class="difficulty easy">Easy</span></div>
            <ul class="options-list">
                <li><label><input type="radio" name="q1" value="A"> A) Automated Test Framework > Test Suites</label></li>
                <li><label><input type="radio" name="q1" value="B"> B) Automated Test Framework > Tests</label></li>
                <li><label><input type="radio" name="q1" value="C"> C) Service Desk > My Tests</label></li>
                <li><label><input type="radio" name="q1" value="D"> D) System Definition > Automated Tests</label></li>
            </ul>
        </div>

        <div class="question-block" data-answer="A">
            <div class="question-text">2. What is the fundamental difference between a Test and a Test Suite in ServiceNow ATF?<span class="difficulty easy">Easy</span></div>
            <ul class="options-list">
                <li><label><input type="radio" name="q2" value="A"> A) A Test contains steps; a Test Suite is a collection of Tests.</label></li>
                <li><label><input type="radio" name="q2" value="B"> B) A Test Suite contains code; a Test only contains text.</label></li>
                <li><label><input type="radio" name="q2" value="C"> C) A Test cannot be automated; a Test Suite is always automated.</label></li>
                <li><label><input type="radio" name="q2" value="D"> D) A Test executes on the server; a Test Suite executes on the client.</label></li>
            </ul>
        </div>

        <div class="question-block" data-answer="C">
            <div class="question-text">3. Which of the following data modifications is NOT rolled back automatically after an ATF test finishes?<span class="difficulty hard">Hard</span></div>
            <ul class="options-list">
                <li><label><input type="radio" name="q3" value="A"> A) A new Incident record inserted during a test step.</label></li>
                <li><label><input type="radio" name="q3" value="B"> B) An update to an existing User record's email address.</label></li>
                <li><label><input type="radio" name="q3" value="C"> C) A new Custom Table created via a background script step.</label></li>
                <li><label><input type="radio" name="q3" value="D"> D) A change to a form field value submitted via the UI.</label></li>
            </ul>
        </div>

        <div class="question-block" data-answer="C">
            <div class="question-text">4. When running a Client-Side test, what happens if a tester manually closes the Client Test Runner browser tab mid-test?<span class="difficulty easy">Easy</span></div>
            <ul class="options-list">
                <li><label><input type="radio" name="q4" value="A"> A) The test automatically switches to server-side mode.</label></li>
                <li><label><input type="radio" name="q4" value="B"> B) The test pauses and waits for the tab to reopen.</label></li>
                <li><label><input type="radio" name="q4" value="C"> C) The test execution fails immediately with an error.</label></li>
                <li><label><input type="radio" name="q4" value="D"> D) The test finishes successfully in the background.</label></li>
            </ul>
        </div>

        <div class="question-block" data-answer="B">
            <div class="question-text">5. What is the primary purpose of the "Impersonate" step in an ATF test?<span class="difficulty easy">Easy</span></div>
            <ul class="options-list">
                <li><label><input type="radio" name="q5" value="A"> A) To gain full administrator access to modify system properties.</label></li>
                <li><label><input type="radio" name="q5" value="B"> B) To test form behavior and access controls from a specific user's persona and role.</label></li>
                <li><label><input type="radio" name="q5" value="C"> C) To generate random mock data for form fields.</label></li>
                <li><label><input type="radio" name="q5" value="D"> D) To bypass client-side UI policies.</label></li>
            </ul>
        </div>

        <div class="question-block" data-answer="C">
            <div class="question-text">6. You want to test a UI Action button that only appears after a form is saved. Which sequence of steps is correct?<span class="difficulty intermediate">Intermediate</span></div>
            <ul class="options-list">
                <li><label><input type="radio" name="q6" value="A"> A) Click UI Action -> Open a New Form -> Set Field Values</label></li>
                <li><label><input type="radio" name="q6" value="B"> B) Open a New Form -> Click UI Action -> Set Field Values</label></li>
                <li><label><input type="radio" name="q6" value="C"> C) Open a New Form -> Set Field Values -> Submit a Form -> Click UI Action</label></li>
                <li><label><input type="radio" name="q6" value="D"> D) Submit a Form -> Open a New Form -> Click UI Action</label></li>
            </ul>
        </div>

        <div class="question-block" data-answer="C">
            <div class="question-text">7. Which type of test step does NOT require an active Client Test Runner tab to execute?<span class="difficulty intermediate">Intermediate</span></div>
            <ul class="options-list">
                <li><label><input type="radio" name="q7" value="A"> A) Click a Component on a Service Portal page</label></li>
                <li><label><input type="radio" name="q7" value="B"> B) Set Field Values on a native UI form</label></li>
                <li><label><input type="radio" name="q7" value="C"> C) Record Insert on a backend table</label></li>
                <li><label><input type="radio" name="q7" value="D"> D) Open a Service Catalog Item</label></li>
            </ul>
        </div>

        <div class="question-block" data-answer="B">
            <div class="question-text">8. What does a "Timeout" error on an ATF test step usually indicate to a tester?<span class="difficulty intermediate">Intermediate</span></div>
            <ul class="options-list">
                <li><label><input type="radio" name="q8" value="A"> A) The ServiceNow instance has run out of subscription licenses.</label></li>
                <li><label><input type="radio" name="q8" value="B"> B) The step took longer than the configured maximum time to find an element or finish execution.</label></li>
                <li><label><input type="radio" name="q8" value="C"> C) The tester's internet connection was lost.</label></li>
                <li><label><input type="radio" name="q8" value="D"> D) The database rollback process failed.</label></li>
            </ul>
        </div>

        <div class="question-block" data-answer="B">
            <div class="question-text">9. How can you pass data (like an Incident Sys ID) generated in Step 2 of a test into Step 5 of the same test?<span class="difficulty hard">Hard</span></div>
            <ul class="options-list">
                <li><label><input type="radio" name="q9" value="A"> A) By copying and pasting the value into the Step 5 configuration manually.</label></li>
                <li><label><input type="radio" name="q9" value="B"> B) By using Step Variables to reference the output of Step 2 dynamically.</label></li>
                <li><label><input type="radio" name="q9" value="C"> C) By saving the data to a local notepad file during execution.</label></li>
                <li><label><input type="radio" name="q9" value="D"> D) By creating a global hardcoded system property.</label></li>
            </ul>
        </div>

        <div class="question-block" data-answer="B">
            <div class="question-text">10. What is the purpose of the "Mutually Exclusive" checkbox on a Test Suite?<span class="difficulty hard">Hard</span></div>
            <ul class="options-list">
                <li><label><input type="radio" name="q10" value="A"> A) It prevents the suite from running on production instances.</label></li>
                <li><label><input type="radio" name="q10" value="B"> B) It ensures that the tests within the suite run sequentially and do not overlap with other parallel tests.</label></li>
                <li><label><input type="radio" name="q10" value="C"> C) It allows only users with the admin role to execute the suite.</label></li>
                <li><label><input type="radio" name="q10" value="D"> D) It hides the test suite from junior QA testers.</label></li>
            </ul>
        </div>

        <div class="question-block" data-answer="B">
            <div class="question-text">11. Which role is explicitly required for a user to design, configure, and execute ATF tests?<span class="difficulty easy">Easy</span></div>
            <ul class="options-list">
                <li><label><input type="radio" name="q11" value="A"> A) itil</label></li>
                <li><label><input type="radio" name="q11" value="B"> B) atf_test_designer</label></li>
                <li><label><input type="radio" name="q11" value="C"> C) personal_developer</label></li>
                <li><label><input type="radio" name="q11" value="D"> D) atf_runtime_user</label></li>
            </ul>
        </div>

        <div class="question-block" data-answer="C">
            <div class="question-text">12. When testing a Service Catalog Item, which step should you use to add the item to the virtual shopping cart?<span class="difficulty intermediate">Intermediate</span></div>
            <ul class="options-list">
                <li><label><input type="radio" name="q12" value="A"> A) Submit a Record</label></li>
                <li><label><input type="radio" name="q12" value="B"> B) Open a Form</label></li>
                <li><label><input type="radio" name="q12" value="C"> C) Order Catalog Item</label></li>
                <li><label><input type="radio" name="q12" value="D"> D) Update Service Portal</label></li>
            </ul>
        </div>

        <div class="question-block" data-answer="B">
            <div class="question-text">13. What happens if a UI Policy makes a field read-only, but your ATF test attempts a "Set Field Values" step on that same field?<span class="difficulty intermediate">Intermediate</span></div>
            <ul class="options-list">
                <li><label><input type="radio" name="q13" value="A"> A) ATF overrides the UI Policy and forces the value in anyway.</label></li>
                <li><label><input type="radio" name="q13" value="B"> B) The step fails because ATF respects UI configurations and cannot edit a read-only field.</label></li>
                <li><label><input type="radio" name="q13" value="C"> C) The test crashes the Client Test Runner tab.</label></li>
                <li><label><input type="radio" name="q13" value="D"> D) The test skips the step and marks it as a warning.</label></li>
            </ul>
        </div>

        <div class="question-block" data-answer="C">
            <div class="question-text">14. Which metric can you review in the ATF Test Results record to diagnose why a visual UI step failed?<span class="difficulty easy">Easy</span></div>
            <ul class="options-list">
                <li><label><input type="radio" name="q14" value="A"> A) System Logs</label></li>
                <li><label><input type="radio" name="q14" value="B"> B) Script Debugger Stack</label></li>
                <li><label><input type="radio" name="q14" value="C"> C) Screenshots automatically captured during the failure</label></li>
                <li><label><input type="radio" name="q14" value="D"> D) Database transaction times</label></li>
            </ul>
        </div>

        <div class="question-block" data-answer="A">
            <div class="question-text">15. How can you configure ATF to run a specific test suite automatically every night at 2:00 AM?<span class="difficulty intermediate">Intermediate</span></div>
            <ul class="options-list">
                <li><label><input type="radio" name="q15" value="A"> A) Create an ATF Scheduled Suite Execution record.</label></li>
                <li><label><input type="radio" name="q15" value="B"> B) Write a custom background workflow.</label></li>
                <li><label><input type="radio" name="q15" value="C"> C) Use an external Windows Task Scheduler.</label></li>
                <li><label><input type="radio" name="q15" value="D"> D) Keep the Client Test Runner open indefinitely on your desk laptop.</label></li>
            </ul>
        </div>

        <div class="question-block" data-answer="D">
            <div class="question-text">16. What is the maximum number of active Client Test Runners you should have open in a single browser window for a single user session?<span class="difficulty hard">Hard</span></div>
            <ul class="options-list">
                <li><label><input type="radio" name="q16" value="A"> A) Five</label></li>
                <li><label><input type="radio" name="q16" value="B"> B) Unlimited</label></li>
                <li><label><input type="radio" name="q16" value="C"> C) Exactly two</label></li>
                <li><label><input type="radio" name="q16" value="D"> D) Only one</label></li>
            </ul>
        </div>

        <div class="question-block" data-answer="A">
            <div class="question-text">17. If you need to write custom JavaScript to validate a complex server-side calculation during an ATF test, which step type should you use?<span class="difficulty hard">Hard</span></div>
            <ul class="options-list">
                <li><label><input type="radio" name="q17" value="A"> A) Run Server Side Script</label></li>
                <li><label><input type="radio" name="q17" value="B"> B) Validate Form State</label></li>
                <li><label><input type="radio" name="q17" value="C"> C) Custom Client Scripting</label></li>
                <li><label><input type="radio" name="q17" value="D"> D) Execute UI Action</label></li>
            </ul>
        </div>

        <div class="question-block" data-answer="A">
            <div class="question-text">18. Why would an ATF test fail during an upgrade validation process from Vancouver to Washington DC?<span class="difficulty intermediate">Intermediate</span></div>
            <ul class="options-list">
                <li><label><input type="radio" name="q18" value="A"> A) Customizations in the instance conflicted with out-of-the-box changes introduced in the new release.</label></li>
                <li><label><input type="radio" name="q18" value="B"> B) ATF is version-locked and cannot run on newer releases.</label></li>
                <li><label><input type="radio" name="q18" value="C"> C) Upgrades erase the entire ATF test history.</label></li>
                <li><label><input type="radio" name="q18" value="D"> D) The automated test framework is only compatible with Utah or older instances.</label></li>
            </ul>
        </div>

        <div class="question-block" data-answer="B">
            <div class="question-text">19. Which category of test steps would you use to verify that an approval record was successfully routed to a manager?<span class="difficulty intermediate">Intermediate</span></div>
            <ul class="options-list">
                <li><label><input type="radio" name="q19" value="A"> A) Service Portal</label></li>
                <li><label><input type="radio" name="q19" value="B"> B) Server-Side > Record Validation</label></li>
                <li><label><input type="radio" name="q19" value="C"> C) Client-Side > Form Validation</label></li>
                <li><label><input type="radio" name="q19" value="D"> D) REST Web Services</label></li>
            </ul>
        </div>

        <div class="question-block" data-answer="B">
            <div class="question-text">20. What is a "Template" in the context of ATF test steps?<span class="difficulty hard">Hard</span></div>
            <ul class="options-list">
                <li><label><input type="radio" name="q20" value="A"> A) A pre-defined layout for emails generated by tests.</label></li>
                <li><label><input type="radio" name="q20" value="B"> B) A reusable sequence of test steps that can be quickly added to new tests to save time.</label></li>
                <li><label><input type="radio" name="q20" value="C"> C) A UI style sheet for the Client Test Runner.</label></li>
                <li><label><input type="radio" name="q20" value="D"> D) A mockup of a core table like Incident or Change.</label></li>
            </ul>
        </div>

        <button type="submit" class="btn-submit">Submit Exam</button>
    </form>

    <div id="result-box"></div>
</div>

<script>
function gradeQuiz() {
    const form = document.getElementById('quiz-form');
    const questionBlocks = document.querySelectorAll('.question-block');
    let score = 0;
    const totalQuestions = questionBlocks.length;

    questionBlocks.forEach((block, index) => {
        const qNum = index + 1;
        const correctAnswer = block.getAttribute('data-answer');
        const selectedOption = form.querySelector(`input[name="q${qNum}"]:checked`);
        const listItems = block.querySelectorAll('.options-list li');

        listItems.forEach(li => {
            li.classList.remove('correct-choice', 'incorrect-choice');
        });

        listItems.forEach(li => {
            const input = li.querySelector('input');
            if (input && input.value === correctAnswer) {
                li.classList.add('correct-choice');
            }
        });

        if (selectedOption) {
            if (selectedOption.value === correctAnswer) {
                score++;
            } else {
                selectedOption.closest('li').classList.add('incorrect-choice');
            }
        }
    });

    const finalPercentage = Math.round((score / totalQuestions) * 100);
    const resultBox = document.getElementById('result-box');
    resultBox.style.display = 'block';

    if (finalPercentage >= 70) {
        resultBox.className = 'pass';
        resultBox.innerHTML = `Result: PASSED!<br>Your Score: ${score} / ${totalQuestions} (${finalPercentage}%)`;
    } else {
        resultBox.className = 'fail';
        resultBox.innerHTML = `Result: FAILED<br>Your Score: ${score} / ${totalQuestions} (${finalPercentage}%)<br>Passing score is 70%. Try again!`;
    }

    resultBox.scrollIntoView({ behavior: 'smooth' });
}
</script>

</body>
</html>

```
