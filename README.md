TamilScript Documentation (தமிழ்ஸ்கிரிப்ட்)
Welcome to the documentation for TamilScript - a custom programming language designed with Tamil keywords. This document outlines the syntax, keywords, and how to write programs in TamilScript.

Table of Contents
Data Types and Variables
Input and Output
Operators
Control Flow (If-Else)
Loops
Functions
Example Program
1. Data Types and Variables
Variables must be declared with their types. TamilScript supports basic numbers and text (strings).

எண் (Number) - Used for all numerical values.
எழுத்து (String) - Used for text, enclosed in double quotes "...".
உண்மை (True) - Boolean true.
பொய் (False) - Boolean false.
Syntax:

tamil

எண் வயது = 25
எழுத்து பெயர் = "தமிழ்"
எண் மதிப்பு       # Defaults to 0
எழுத்து காலி     # Defaults to ""
2. Input and Output
Interacting with the user is done using simple keywords.

காட்டு (Print) - Prints a value to the output screen.
பெறு (Input) - Pauses execution and waits for the user to type something and assigns it to a variable.
Syntax:

tamil

எழுத்து பெயர்
காட்டு "உங்கள் பெயரை உள்ளிடவும்:"
பெறு பெயர்
காட்டு "வணக்கம், " + பெயர்
3. Operators
TamilScript supports standard mathematical and logical operations.

Mathematical:

+ (கூட்டல் / Addition)
- (கழித்தல் / Subtraction)
* (பெருக்கல் / Multiplication)
/ (வகுத்தல் / Division)
% (மீதி / Modulo)
^ (அடுக்கு / Power)
Relational (Comparison):

== (சமம் / Equal)
!= (சமமில்லை / Not equal)
> (பெரியது / Greater than)
< (சிறியது / Less than)
>= (பெரியது அல்லது சமம் / Greater than or equal)
<= (சிறியது அல்லது சமம் / Less than or equal)
Logical:

மற்றும் (AND)
அல்லது (OR)
இல்லை (NOT)
4. Control Flow (If-Else)
Make decisions in your code using conditional blocks. Every block must be closed with the முடிவு (End) keyword.

என்றால் (If)
இல்லை என்றால் (Else If)
இல்லையெனில் (Else)
முடிவு (End)
Syntax:

tamil

எண் வயது = 18
என்றால் வயது > 18
    காட்டு "நீங்கள் பெரியவர்"
இல்லை என்றால் வயது == 18
    காட்டு "சரியாக 18 வயது"
இல்லையெனில்
    காட்டு "நீங்கள் சிறியவர்"
முடிவு
5. Loops
TamilScript supports both While and For loops.

While Loop (வரை)
Executes code as long as a condition is true.

வரை (While)
முடிவு (End)
tamil

எண் எண் = 1
வரை எண் <= 5
    காட்டு எண்
    எண் = எண் + 1
முடிவு
For Loop (ஒவ்வொரு)
Iterates over a numerical range.

ஒவ்வொரு (For)
வரம்பு (Range)
முடிவு (End)
Syntax: ஒவ்வொரு [மாறி] = வரம்பு [தொடக்கம்], [முடிவு], [படி] (Note: Step/படி is optional and defaults to 1)

tamil

# 1 முதல் 5 வரை அச்சிடும்
ஒவ்வொரு i = வரம்பு 1, 5
    காட்டு i
முடிவு
# 1 முதல் 10 வரை 2 படிகளில் அச்சிடும் (1, 3, 5...)
ஒவ்வொரு x = வரம்பு 1, 10, 2
    காட்டு x
முடிவு
Loop Controls
நிறுத்து (Break) - Exits the loop immediately.
தொடர் (Continue) - Skips to the next iteration of the loop.
6. Functions
You can define reusable blocks of code using functions.

செயல் (Function)
திருப்பு (Return)
முடிவு (End)
Syntax:

tamil

# இரண்டு எண்களை கூட்டும் செயல்
செயல் கூட்டல்(அ, ஆ)
    திருப்பு அ + ஆ
முடிவு
எண் விடை = கூட்டல்(10, 20)
காட்டு விடை
7. Example Program
Here is a full example program demonstrating how to use multiple features of TamilScript together to calculate the factorial of a number.

tamil

# Factorial Program / காரணியப் பெருக்கம்
செயல் காரணியம்(n)
    என்றால் n <= 1
        திருப்பு 1
    இல்லையெனில்
        திருப்பு n * காரணியம்(n - 1)
    முடிவு
முடிவு
எண் உள்ளீடு_எண்
காட்டு "ஒரு எண்ணை உள்ளிடவும்:"
பெறு உள்ளீடு_எண்
எண் விடை = காரணியம்(உள்ளீடு_எண்)
காட்டு "விடை: "
காட்டு விடை
