## Code

One of many places where you can find the code for the Mini Quizzes.
[history.html](https://github.com/JakubPonulak/5_hackers/blob/main/templates/class_topics/history.html)

A single canvas element at the bottom of each subject page is where the quizzes are displayed, too.

The JS actually runs the quizzes. It is at the bottom of each subject page. ( Soon it will only be present in base.html )

## Video

## Written Response

1. Provide a written response that does all three of the following:

   a. Describes the overall purpose of the program

   **The purpose of my program is to allow users to engage in our website further and deeper. I am trying to make our viewers actually learn and understand the information on our website and prove themselves with a small challenge.**

   b. Describes what functionality of the program is demonstrated in the video

   **NOT DONE YET.**

   c. Describes the input and output of the program demonstrated in the video

   **There are many inputs and outputs in my program. One input is the question data. If the subject is math, the math question data is inputted. Another input may be the player input by clicking on a answer and then clicking submit. One output is the questions to the screen. Another output is whether or not the player selected the correct answer.**

2. Capture and paste two program code segments you developed during the administration of this task that contain a list (or other collection type) being used to manage complexity in your program.

   a. The following code represents the object that holds the questions to the quizzes. It is in the form of a dictionary which holds question data as a list. 

   ```
    let miniQuizzesData = {

        math: [

            [1, 'What is three fifths of 100?', '60', '20', '5', '40',],
            [1, 'If David’s age is 27 years old in 2011. What was his age in 2003?', '19 years', '20 years', '37 years', '17 years',],
            [1, 'What is the remainder of 21 divided by 7?', 'None of these', '7', '1', '21',],
            [1, 'My number has a 7 in the ones place, and is less than 80 but greater than 70. What is my number?', '77', '75', '73', '71',],
            [1, 'How many years are there in a decade?', '5', '10', '20', '100',],
            [1, 'What is the square of 15?', '225', '252', '30', '15',],
            [1, 'How many months are there in a century?', '1200', '120', '12000', '12',],
            [1, '19 + ..... = 42', '23', '22', '24', '13',],
            [1, 'What is the symbol for pi?', '€', 'π', 'Ω', '∞',],
            [1, 'Arrange the numbers in ascending order: 36, 12, 29, 21, 7.', '7, 12, 21, 29, 36', '36, 29, 21, 12, 7', '36, 29, 7, 21, 12', 'None of these',],
            [1, 'What is the greatest two digit number?', '99', '100', '90', '11',],
            [1, 'How much is 90 – 19?', '71', '72', '61', 'None of these',],
            [2, 'What is 20 divisible by?', '2', '4', '3', '6',],
            [2, 'What is 30 divisible by?', '6', '15', '9', '8',],
            [2, 'What is 100 divisible by?', '10', '25', '45', '55',],
            [2, 'What is 50 divisible by?', '10', '25', '15', '45',],
            [2, 'What is 63 divisible by?', '9', '72', '61', '19',],
            [2, 'What is 70 divisible by?', '35', '10', '4', '6',],
            [1, 'Find the value of x; if x = (2 × 3) + 11.', '17', '55', '192', '66',],
            [1, 'What is the smallest three digit number?', '100', '101', '111', '999',],
            [1, 'How much is 190 – 87 + 16?', '119', '87', '261', '103',],
            [1, 'What is 1000 × 1 equal to?', '1000', '1', '0', 'None of these',],
            [1, 'How many sides are there in a nonagon?', '9', '5', '3', '7',],
            [1, 'How many months have 30 days.', '4', '5', '6', '11',],
            [1, 'Which number occurs before 9019?', '9099', '9109', '9091', 'None of these',],
            [1, 'In words number 14 can be written as ……', 'Fourteen.', 'Fourtien', 'Fortin', 'Forteen',]


        ],

        literature: [

            [1, 'Which one of these plays  was not written by        Shakespeare?', 'Machinal', 'Hamlet', 'King Lear', 'Twelfth Night',],
            [1, 'Who is the author of "To  Kill a Mockingbird"?', 'Harper Lee', 'Ernest Hemingway', 'Virginia Woolf', 'George Orwell',],
            [1, 'When was "1984" written?', '1948', '1964', '1984', '1998',],
            [1, 'Where did the famous King Arthur live?', 'Camelot', 'Nottingham', 'Sherwood', 'Glasgow',],
            [1, 'How many difficult tasks  did Hercules have to      complete?', '12', '16', '5', '9',],
            [1, 'In what century does "The Great Gatsby" take place?', '20th', '18th', '21st', '16th',],
            [1, 'Where does "Lord of the   Flies" take place?', 'An island', 'England', 'America', 'The Philippines',],
            [1, 'Who is the protagonist of the series "Lord of the   Rings"?', 'Frodo Baggins', 'Bilbo Baggins', 'Gandalf', 'Merlin',],

        ],

        science: [

            [1, 'What element has the atomic number    80?', 'Mercury', 'Oxygen', 'Nitrogen', 'Arsenic'],
            [1, 'What is the atomic mass   for Gold?', '196.97', '148.4', '156.92' , '123.1'],
            [1, 'What part of the cell contains the DNA and RNA?', 'Nucleus', 'cells', 'proteins', 'virus'],
            [1, 'What is the threadlike structure that carries our genetic    information? ', 'Chromosomes' , 'DNA' , 'Nucleus' , 'cells'],
            [1, 'What is the membrane bound structure that is the basic unit of   life?', 'Cells', 'proteins', 'oxygen', 'Carbon'],
            [1, 'What is the powerhouse of the cell?', 'Mitochondria', 'ribosome', 'nucleus', 'nucleolus'],
            [1, 'what element has the symbol Ca?', 'Calcium', 'Carbon', 'Cobalt', 'Copper'],
            [2, 'Which of these elements is an alkaline    metal?', 'Radium', 'Magnesium', 'sodium', 'titanium'],
            [1, 'Which element has the most    protons?', 'Uranium', 'Gold', 'Silver', 'Lead'],

        ],

        history: [

            [1, 'What was the first European country to establish permanent settlements in the New World?', 'Britain', 'Spain','India', 'Portugal' ],
            [1, 'What was the first European country to establish permanent settlements in the New World?', 'Britain', 'Spain','India', 'Portugal' ]




        ]


    }

    function drawRoundedRect(x, y, width, height, roundness) {

        let smallSide = width > height ? height : width

        ctx.beginPath();
        ctx.moveTo(x + roundness * smallSide / 2, y);
        ctx.lineTo(x + width - roundness * smallSide / 2, y);
        ctx.quadraticCurveTo(x + width, y, x + width, y + roundness * smallSide / 2);
        ctx.lineTo(x + width, y + height - roundness * smallSide / 2);
        ctx.quadraticCurveTo(x + width, y + height, x + width - roundness * smallSide / 2, y + height);
        ctx.lineTo(x + roundness * smallSide / 2, y + height);
        ctx.quadraticCurveTo(x, y + height, x, y + height - roundness * smallSide / 2);
        ctx.lineTo(x, y + roundness * smallSide / 2);
        ctx.quadraticCurveTo(x, y, x + roundness * smallSide / 2, y);

        ctx.fill();
        ctx.stroke();

    }

    function writeText(text, x, y, cutoff) {

        for (let i = 0; i < Math.ceil(text.length / cutoff); i++) {

            ctx.fillText(text.substr(i * cutoff, cutoff), x, y + 30 * i)

        }

    }

    let mouseX;
    let mouseY;

    c = document.getElementById('miniQuiz');

    c.addEventListener('mousemove', e => {
            mouseX = e.offsetX;
            mouseY = e.offsetY;

            console.log(mouseX)
    });

    let question = miniQuizzesData.math[Math.floor(Math.random() * miniQuizzesData.math.length)]

    c.width = 1000
    c.height = 500

    ctx = c.getContext("2d");

    function animate() {
        requestAnimationFrame( animate )


        ctx.fillStyle = 'white';
        ctx.lineWidth = 18
        ctx.strokeStyle = 'black';
        drawRoundedRect(20, 20, c.width - 40, c.height - 40, 0.2)

        ctx.lineWidth = 10;
        ctx.strokeStyle = 'lightblue';
        drawRoundedRect(20, 20, c.width - 40, c.height - 40, 0.2)

        ctx.fillStyle = 'red'
        ctx.font = 'bold 32px serif';

        writeText(question[1], 40, 80, 26)

        let questionCount = question.length - 2



        for (let i = 1; i < question.length - 1; i++) {

            ctx.fillStyle = 'lightblue'
            ctx.strokeStyle = 'lightblue'
            if (
                mouseX > 500 &&
                mouseX < 1500 &&
                mouseY > -30 + 80 + (i - 1) * ((c.height - 200) / questionCount) &&
                mouseY < -30 + 80 + (i) * ((c.height - 200) / questionCount)
            ) drawRoundedRect(500, -25 + 80 + (i - 1) * ((c.height - 200) / questionCount), 300, 30, 0.1)

            ctx.fillStyle = 'black'
            writeText(i + ': ', 500,  80 + (i - 1) * ((c.height - 200) / questionCount), 25)
            ctx.fillStyle = 'red'
            writeText(question[i + 1], 515 + i.toString().length * 25,  80 + (i - 1) * ((c.height - 200) / questionCount), 25)

        }

        ctx.beginPath();
        ctx.strokeStyle = 'black';
        ctx.lineWidth = 5;
        ctx.moveTo(c.width / 2 - 30, 50);
        ctx.lineTo(c.width / 2 - 30, c.height - 50);
        ctx.stroke();

    }

    animate()

</script>
   ```
   b. The second program code segment must show the data in the same list being used, such as creating new data from the existing data or accessing multiple elements in the list, as part of fulfilling the program’s purpose. 

   ```
   for (let i = 1; i < question.length - 1; i++) {

            ctx.fillStyle = 'lightblue'
            ctx.strokeStyle = 'lightblue'
            if (
                mouseX > 500 &&
                mouseX < 1500 &&
                mouseY > -30 + 80 + (i - 1) * ((c.height - 200) / questionCount) &&
                mouseY < -30 + 80 + (i) * ((c.height - 200) / questionCount)
            ) drawRoundedRect(500, -25 + 80 + (i - 1) * ((c.height - 200) / questionCount), 300, 30, 0.1)

            ctx.fillStyle = 'black'
            writeText(i + ': ', 500,  80 + (i - 1) * ((c.height - 200) / questionCount), 25)
            ctx.fillStyle = 'red'
            writeText(question[i + 1], 515 + i.toString().length * 25,  80 + (i - 1) * ((c.height - 200) / questionCount), 25)

        }
   ```
   c.  Identify the name of the list being used in this response

   **The name of the list is "websitePages"**

   d. Describe what the data contained in the list represent in your program

   **The data stored in the list represent page names and the paths for their individual links.**

   e. Explain how the selected list manages complexity in your program code by explaining why your program code could not be written, or how it would be written differently, if you did not use the list. 

   **If I had not used a list, I would have needed to include all the page names and paths in the function, which would have made it a lot longer, and would also make adding more pages a longer process. It would also been more difficult or would require more code to classify the pages into specific categories. Using an external list (as a parameter) also allows other programers to use their own lists instead of modifying the program.**

3. Capture and paste two program code segments you developed during the administration of this task that contain a student-developed procedure that implements an algorithm used in your program and a call to that procedure. 

   a. The first program code segment must be a student-developed procedure that:

      * Defines the procedure’s name and return type (if necessary)

      * Contains and uses one or more parameters that have an effect on the functionality of the procedure

      * Implements an algorithm that includes sequencing, selection, and iteration 

   ```

   function SearchMain(list = websitePages, textcolor = 'white',nullcolor = 'red', SearchID = 'SearchInput', ResultID = 'SearchResult', DebugMode = false, NoRText = 'No Results') {
            let input = document.getElementById(SearchID);
            let filter = input.value.toUpperCase(); // the user's input is changed to uppercase so that the search is not case-sensitive
            document.getElementById(ResultID).innerHTML = '| ' 
            if (DebugMode === false) {
                for (i = 0; i < list.length; i++) { 
                    if (list[i].name.toUpperCase().includes(filter)) { 
                        let link = list[i].path
                        let title = list[i].name
                        let output = `<a href='${link}'>${title}</a>` + ' | ' //this allows multiple links to be included in the result
                        document.getElementById(ResultID).innerHTML += output
                        document.getElementById(ResultID).style.color = textcolor
                    }
                    if (filter === '') { 
                        document.getElementById(ResultID).innerHTML = NoRText
                        document.getElementById(ResultID).style.color = nullcolor
                    }
                }
            }
            else {
                for (i = 0; i < list.length; i++) {
                    let link = list[i].path
                    let title = list[i].name
                    let output = `<a href='${link}'>${title}</a>` + ' | ' //this allows multiple links to be included in the result
                    document.getElementById(ResultID).innerHTML += output
                    document.getElementById(ResultID).style.color = textcolor
                }
                document.getElementById(ResultID).innerHTML += '<br>' + `<p id='NoRText'>${NoRText}</p>`
                document.getElementById('NoRText').style.color = nullcolor
                }
        }

   ```
   b. The second program code segment must show where your student-developed procedure is being called in your program.

   ```
   <input type="text" id="SearchInput" onkeyup="SearchMain(list = websitePages, textcolor = 'grey', nullcolor = 'blueviolet', SearchID = 'SearchInput', ResultID = 'SearchResult', DebugMode = false)" placeholder="Search for pages" title="Search for pages">
    <!-- here the search function is called with "onkeyup", meaning whenever a key input is let go.
    This allows users to make searches without hitting a submit button -->
   ```
   c. Describe in general what the identified procedure does and how it contributes to the overall functionality of the program

   **This procedure is dependent on one parameter, "DebugMode", being set to true or false. If it is set to false, the procedure takes the user's input, changes it to be all uppercase (so that the search is not case-sensitive), and checks it agains items in the list "websitePages". If the input matches one or multiple items in the list, the procedure changes the result HTML element to show the names of the pages along with their respective links. If the input is left blank, the procedure changes the HTML elements to show "No Result". However, if "DebugMode" is set to true, the procedure returns all the items in the list along with the "No Result" message, no matter what the user's input is.**

   d. Explains in detailed steps how the algorithm implemented in the identified procedure works. Your explanation must be detailed enough for someone else to recreate it.

   **The algorithm (for when "DebugMode" is set to false) uses a for loop, which uses a variable set to equal the length of "websitePages", to iterate through the items in the list "websitePages". Then, if the user's input matches part of the list, the algorithm takes the item or items from the list that match, and converts it into a link with a unique name and path.**

4. Provide a written response that does all three of the following:

   a. Describes two calls to the procedure identified in written response 3. Each call must pass a different argument(s) that causes a different segment of code in the algorithm to execute.

   First Call: **The user sets "DebugMode" equal to false in the parameters of the function when it is called in HTML.**

   Second Call: **The user sets "DebugMode" equal to true in the parameters of the function when it is called in HTML.**

   b. Describes what condition(s) is being tested by each call to the procedure

   Condition(s) tested by the first call: **The condition tested is if "DebugMode" is set to false, which means the program should run normally.**

   Condition(s) tested by the second call: **The condition tested is if "DebugMode" is set to anything except false (using else statement), which means the program should run in Debugging Mode.**

   c. Identifies the result of each call

   Result of the first call: **The function runs normally, which means that list items matching the user's input are printed below the search bar as a link.**

   Result of the second call: **The procedure runs in Debugging Mode, which means that all the items in the list and the "No Results" message are printed underneath the search bar. This is so that programers can test the procedure and find errors easily.**

 