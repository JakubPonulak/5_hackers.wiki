1. Provide a written response that does all three of the following:

a. Describes the overall purpose of the program
> * * This is a snake game that was implemented in order to add a form of a brain break and make it more fun for those who are trying to learn. It would be a short break for individuals to contrast the academic aspects of our website.

b. Describes what functionality of the program is demonstrated in the video

NOT DONE

c. Describes the input and output of the program demonstrated in the video

NOT DONE 

2. Capture and paste two program code segments you developed during the administration of this task that contain a list (or other collection type) being used to manage complexity in your program.

a. This code represents the object that holds the questions to the quizzes. It is in the form of a dictionary that holds question data as a list.

let miniQuizzesData = {
   
   science: [
  
    [1, 'What element has the atomic number    80?', 'Mercury', 'Oxygen', 'Nitrogen', 'Arsenic'],
    [1, 'What is the atomic mass   for Gold?', '196.97', '148.4', '156.92' , '123.1'],
    [1, 'What part of the cell contains the DNA and RNA?', 'Nucleus', 'cells', 'proteins', 'virus'],
    [1, 'What is the threadlike structure that carries our genetic information? ', 'Chromosomes' , 'DNA' , 'Nucleus' , 'cells'],
    [1, 'What is the powerhouse of the cell?', 'Mitochondria, nucleus, plasma, cell wall'],
    [1, 'What is the Symbol for oxygen?', 'O, C, B, N'],
    [1, 'What is the Symbol for Calcium', 'Ca, C, Cl, F' ],
    [1, 'What is the heaviest element?', 'Lawrencium, Mercury, Tungsten, Titanium'],
    [1, 'Which element is an alkali metal?', 'Sodium, Copper, Uranium, Gold'],
    [1, 'Which element is a Noble gas?', 'Neon, Oxygen, Sodium, Silver'],

    ],

 }

b. The second program code segment must show the data in the same list being used, such as creating new data from the existing data or accessing multiple elements in the list, as part of fulfilling the program’s purpose.


    <style>
        body {
            text-align: center;
            font-size: x-large;
        }
        .col-12 {
            max-width: 70%;
        }

    </style>
    <h1>Physics Class Experience</h1>
    <div class="row justify-content-center">
        <div class="w-100"></div>
        <div class="col-12">
            In Physics, you complete a lot of worksheets that are given by the teacher. The teacher usually goes over the answer to the worksheets the next day in class.
            The students learn a lot about certain formulas that allow them to calculate the speed, velocity, and acceleration of objects. There a multiple units where
            students learn new topics using different formulas.
        </div>
        <br>
        <br>
        <br>
        <br>
        <div class="w-100"></div>
        <h2></h2>
        <div class="w-100"></div>
        <div class="col-12">

            <br>
            <br>
            <br>
            <table class="row justify-content-center">
                <tr>
                    <th style="height:30px;width:400px;text-align:center;"> Formulas </th>
                    <th style="height:30px;width:400px;text-align:center;"> Math </th>
                </tr>
                <tr>
                    <td>
                        In Physics you are given a bunch of formulas, you need to be able to recognize which formula is appropriate for the given problem.
                        You need to be able to make the proper calculations for all the formulas, since the answers could be related to each other.
                    </td>
                    <td>
                        You need to be able to make simple math calculations such as multiplication, addition, subtraction and division.
                        Knowing these will make the class very easy to follow and understand.
                    </td>
                </tr>
            </table>

        </div>
        <div class="w-100"></div>
        <br>
        <img src="/static/assets/kevinImages/physicsL.jpg">
    </div>

c. Identify the name of the list being used in this response

The name of the list/dictionary is "miniQuizzesData"

d. Describe what the data contained in the list represent in your program
> * The list is still in progress however, for now an idea that we are leading towards is making it so that the snake can turn into different colors and different speeds can be implemented. 

e. Explain how the selected list manages complexity in your program code by explaining why your program code could not be written, or how it would be written differently if you did not use the list.
>  * In our eyes the list adds more of creative aspect to the game and can be more personalized to the user. This could be written differently if we didn't use a list and instead used an option to use between 2 colors. 


3. Capture and paste two program code segments you developed during the administration of this task that contain a student-developed procedure that implements an algorithm used in your program and a call to that procedure.

{% extends "layouts/base.html" %}

{% set project = "Games" %}

{% block body %}
    <h3>Simple Snake Game</h3>

    <style>
        html, body {
            height: 100%;
            margin: 0;
        }



        canvas {
            border: 1px solid white;
        }
    </style>

    <canvas width="400" height="400" id="game"></canvas>
    <script>
        var canvas = document.getElementById('game');
        var context = canvas.getContext('2d');

        var grid = 16;
        var count = 0;

        var snake = {
            x: 160,
            y: 160,

            // snake velocity. moves one grid length every frame in either the x or y direction
            dx: grid,
            dy: 0,

            // keep track of all grids the snake body occupies
            cells: [],

            // length of the snake. grows when eating an apple
            maxCells: 4
        };
        var apple = {
            x: 320,
            y: 320
        };

        // get random whole numbers in a specific range
        // @see https://stackoverflow.com/a/1527820/2124254
        function getRandomInt(min, max) {
            return Math.floor(Math.random() * (max - min)) + min;
        }

        // game loop
        function loop() {
            requestAnimationFrame(loop);

            // slow game loop to 15 fps instead of 60 (60/15 = 4)
            if (++count < 4) {
                return;
            }

            count = 0;
            context.clearRect(0,0,canvas.width,canvas.height);

            // move snake by it's velocity
            snake.x += snake.dx;
            snake.y += snake.dy;

            // wrap snake position horizontally on edge of screen
            if (snake.x < 0) {
                snake.x = canvas.width - grid;
            }
            else if (snake.x >= canvas.width) {
                snake.x = 0;
            }

            // wrap snake position vertically on edge of screen
            if (snake.y < 0) {
                snake.y = canvas.height - grid;
            }
            else if (snake.y >= canvas.height) {
                snake.y = 0;
            }

            // keep track of where snake has been. front of the array is always the head
            snake.cells.unshift({x: snake.x, y: snake.y});

            // remove cells as we move away from them
            if (snake.cells.length > snake.maxCells) {
                snake.cells.pop();
            }

            // draw apple
            context.fillStyle = 'red';
            context.fillRect(apple.x, apple.y, grid-1, grid-1);

            // draw snake one cell at a time
            context.fillStyle = 'green';
            snake.cells.forEach(function(cell, index) {

                // drawing 1 px smaller than the grid creates a grid effect in the snake body so you can see how long it is
                context.fillRect(cell.x, cell.y, grid-1, grid-1);

                // snake ate apple
                if (cell.x === apple.x && cell.y === apple.y) {
                    snake.maxCells++;

                    // canvas is 400x400 which is 25x25 grids
                    apple.x = getRandomInt(0, 25) * grid;
                    apple.y = getRandomInt(0, 25) * grid;
                }

                // check collision with all cells after this one (modified bubble sort)
                for (var i = index + 1; i < snake.cells.length; i++) {

                    // snake occupies same space as a body part. reset game
                    if (cell.x === snake.cells[i].x && cell.y === snake.cells[i].y) {
                        snake.x = 160;
                        snake.y = 160;
                        snake.cells = [];
                        snake.maxCells = 4;
                        snake.dx = grid;
                        snake.dy = 0;

                        apple.x = getRandomInt(0, 25) * grid;
                        apple.y = getRandomInt(0, 25) * grid;
                    }
                }
            });
        }

        // listen to keyboard events to move the snake
        document.addEventListener('keydown', function(e) {
            // prevent snake from backtracking on itself by checking that it's
            // not already moving on the same axis (pressing left while moving
            // left won't do anything, and pressing right while moving left
            // shouldn't let you collide with your own body)

            // left arrow key
            if (e.which === 37 && snake.dx === 0) {
                snake.dx = -grid;
                snake.dy = 0;
            }
            // up arrow key
            else if (e.which === 38 && snake.dy === 0) {
                snake.dy = -grid;
                snake.dx = 0;
            }
            // right arrow key
            else if (e.which === 39 && snake.dx === 0) {
                snake.dx = grid;
                snake.dy = 0;
            }
            // down arrow key
            else if (e.which === 40 && snake.dy === 0) {
                snake.dy = grid;
                snake.dx = 0;
            }
        });

        // start the game
        requestAnimationFrame(loop);
    </script>
{% endblock %}

a. The first program code segment must be a student-developed procedure that:

Defines the procedure’s name and return type (if necessary)

Contains and uses one or more parameters that have an effect on the functionality of the procedure

Implements an algorithm that includes sequencing, selection, and iteration

b. The second program code segment must show where your student-developed procedure is being called in your program.

c. Describe in general what the identified procedure does and how it contributes to the overall functionality of the program

NOT DONE YET 

d. Explains in detailed steps how the algorithm implemented in the identified procedure works. Your explanation must be detailed enough for someone else to recreate it.

NOT DONE YET 
4. Provide a written response that does all three of the following:

a. Describes two calls to the procedure identified in written response 3. Each call must pass a different argument(s) that causes a different segment of code in the algorithm to execute.

NOT DONE

b. Describes what condition(s) is being tested by each call to the procedure

NOT DONE

c. Identifies the result of each call

NOT DONE







