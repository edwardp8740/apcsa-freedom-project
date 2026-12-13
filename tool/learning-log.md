# Tool Learning Log

## Tool: **Godot**

## Project: **Mystery Thriller Game**

---

### 10/19/26:

- I'm starting off by looking at the documentations of Godot.
    - I've read the introductions and I found it provides videos to help beginners out, I will these videos to start off my learning
- In the video we learned about all the importants parts of Godot to know
    - Scenes are reusable templates that represent anything in your game.
    - Nodes are the building blocks of scenes. They are the elements you see in the viewport.
    - Scripts are text files that give instructions to the computer. You can attach them to nodes to control their behavior.
    - Signals are events that nodes emit to report what's happening in the game. You can connect signals to scripts to run code when an event occurs.
- It showed me a website like free code camp (fcc) where we learn about GDScript which is important to creating games with Godot since GDScript tells the stuff in the game what to do
    - [link](https://gdquest.github.io/learn-gdscript/#drawing-a-rectangle)
    - Completed a few lessons from this about GDScript
        - Learned about some basics of GDScript, notes about the code are in a google doc
- I plan on following the documentation about Godot to learn more about how Godot works and then follow the the `Your first 2D game` section

### 11/3/26:

- I looked into a video where it shows how to create a 2D game and it said that I should know some GDScript before getting started
    - It referred back to the fcc like lessons
- I did more lessons, learned how to call and create functions, variables/sub-variables, etc.
    - To create a function you must use the key word `func` and use `:` instead of `{}` to show what's inside the function.
        - ```Java
            func name(parameter1, ...):
                instruction_1
                intruction_2
                ...
          ```

        - names can NOT have spaces, it has to start with a letter or an underscore. You can't begin with a number, but you can use numbers after the first character.

    - Variables are just about the same as they would be in js/java but don't need an ending statement, `;`
        - ```java
            var rotation = 0
          ```

            - **NOTE**: Variables can change to anything, so it can change from numbers to text, becareful for this.78
        - Sub-variables are basically variables within variables, like specifying from living room to the table in the living room
            - ```Java
                func run():
                    position.x = 200
                    position.y = 250
              ```
            - it has x and y sub-variables. They respectively control the horizontal and vertical size of the game entity.
                - To access those X and Y sub-components, you add a dot (".") after the variable name.

### 11/16/26

- Today I have learned how to loop code, it's different than from something like js and java
    - ```java
        func _processed(delta):
            rotate(.05)
      ```

        - Delta represents a time difference. It's the time it took Godot to complete the previous frame, in seconds.
- I also learned about using delta to make gameplay smoother and less buggy.
    - ```java
        func _processed(delta):
            rotate(3.0*delta)
      ```

        - When multiplying by delta, you make motion time-dependent rather than frame-dependent. That's essential to make your game consistent and fair.
    - The time it takes to display a new frame varies.
        - If you don't take that time into account in your code, your game will have gameplay issues and bugs. Godot provides that time to the \_process() function through the delta parameter.
        - Example [here](https://gdquest.github.io/learn-gdscript/#time-delta) for what is said above
    - Frame times vary from computer to computer and from frame to frame during gameplay. Because frame times vary, if delta is not used, movement speed will differ for each player, making the game inconsistent and messy.

### 11/23/26
* Use variables to make code easier to read, ex of how you would do that:
    ```java
    var angular_speed = 4; 
    func _process(delta):
        rotate(angular_speed*delta)
    ```
    * Labeling a value makes the code easier for us to read now and in the future.
* If we define variables outside of functions, we can re-use them in different functions
    * because any function can use variables we define outside of them, we call these variables script-wide.
* To use a condition, we must use the `if` keyword, followed by the condition and then the output\
    ```java
    func health(amount):
        health+=amount
        if health > 100:
            health = 100
    ```
    * Note that you can also use the `else` keyword if there's suppose to be another output
    ```java
    func run():
        var speed = 120
        if speed < 100:
            print("You're slow!")
        else: 
            print("You're fast!")
    ```  
    * Extra: `print("")` is used to print something to the screen

### 11/30/26
* Use multiplication for games
    * this can be done in a way where each time you level up in a game, your max health increase
    * ex:
    ```Java
        var level=1
        var max_health=100
        func level_up():
            level+=1
            max_health*=1.1
    ```
* Vector2 is a 2D vector that represents 2D coordinates
    * In Godot, 2D vectors are a common value type named Vector2,
    * they store two decimal numbers: one for the X coordinate and one for the Y coordinate.
    * They allow you to represent a character's movement speed and direction, calculate the distance to a target, and more, with little code.
        * look at [example](https://gdquest.github.io/learn-gdscript/#2d-vectors) in lesson to see what you can do with Vector2
    * Scale and Position is a Vector2
        * ex:
            ```Java
                func level_up():
                scale+= Vector2( 0.2, 0.2)
            ```
            * .The code Vector2(0.2, 0.2) constructs a new Vector2 value with its x set to 0.2 and its y set to 0.2, respectively.

* You can use a while loop to make the computer repeat a block of code until you meet a specific condition or decide to break from the loop.
    * ex:
        ```Java
            var number = 1
            while number < 4:
                print(number)
                number += 1
        ```
        * If you're not careful, your while loop can run infinitely. In that case, the application will freeze
### 12/13/26
* Unlike while loops, for loops don't run forever, so you're much less likely to get infinite loop bugs in your game. We recommend using for loops instead of while loops because of this.
    * ex: (THE CODE BELOW IS A **WHILE** LOOP)
        ```Java
            var number = 0
            while number < 3:
                cell += Vector2(1,1)
        ```
    * (THIS IS WHAT IT WOULD lOOK LIKE AS A **FOR** LOOP)
        ```Java
            for number in range(3):
            cell += Vector2(1,1)
        ```
    * Godot has the helper function range(). Calling range(n) creates a list of numbers from 0 to n - 1.
        * So calling range(3) outputs the list of numbers [0, 1, 2], and range(5) outputs [0, 1, 2, 3, 4].*
    * Notice that number is just a temporary variable. You create it when defining the loop, and the loop takes care of changing its value. Also, you can name this variable anything you want.
    * 
        ```Java
            for element in [3,5,7]:
            print(element)
        ```
* We write arrays this way in GDScript:

    * 
        ```Java
            var name = [value_1 , value_2 , ...]
        ```
        * You start with an opening square bracket. Then, you write comma-separated values that compose the array. Finally, you need a closing square bracket to complete the array.

    * Here are a couple of valid arrays. Notice how you can mix values, and how they don't need to follow one another.

        * 
            ```Java
                [1 , 2 , 6, 7]
                [Vector2(0,0), Vector2(4,3), 5, -1.0]
            ```
            * Because arrays themselves are a value type, just like numbers or Vector2, we can assign arrays to variables to reaccess them later.
    * In computer programming, we use arrays all the time. Precisely, you'll use them whenever you need to store a list of things. You always need lists of things in games:
        * The player's party in an RPG.
        * The items in the player's inventory.
        * The high scores in an arcade game.
        * The objects in the game world.
    
        All of those and many more rely on arrays.



 <!--
- Links you used today (websites, videos, etc)
- Things you tried, progress you made, etc
- Challenges, a-ha moments, etc
- Questions you still have
- What you're going to try next
  -->
