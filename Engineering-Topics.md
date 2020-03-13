https://docs.google.com/document/d/1orN_oDi02l8OIfWWCBnxiVmCp_FpyrLzxKd9yErGpVY/edit?usp=sharing

Solving Problems
When solving a problem like in a code interview, this articles outlines five steps on how to approach it:
Read the problem completely twice.
You have to completely understand the problem in order to solve it. If you can explain the problem to someone else, then you’re good to go.
Solve the problem manually with 3 sets of sample data.
“Let’s look at a very basic example, reversing a string.


If I give you a string “Zebra”, and ask you to reverse it, most people will do the following manual steps.


Write “Zebra” down.
Start a new word, and put “a” as the first letter.  (Why –> because it is the last letter, we want to start here)
Put “r” down as the 2nd letter.  (Why –> because it is the next letter backwards from the last letter we copied)
Put “b” down as the 3rd letter.  (Why –> same as above)
Etc“
Optimize the manual steps.
 Simplify the manual steps like this: “Write “Zebra” down.
Start at the last letter in the word and create a new empty word.
Append the current letter to the new word
If there is a previous letter, make the previous letter the current letter and start back at 3.”
Write the manual steps as comments or pseudo-code.
“/ NewWord = “”
// Loop backwards through word to reverse
//   NewWord += CurrentLetter
// Return NewWord”
Replace the comments or pseudo-code with real code.


String newWord =""




for(int index = oldWord.Length – 1; index <= 0; index—)


  newWord += oldWord[index];


return newWord;


Optimize the real code.
Not necessary, but you can optimize the code by making it more “dry” and cutting out some lines if you’re able to. 
https://simpleprogrammer.com/solving-problems-breaking-it-down/
Act like you make $1000/hr
If you’re chronically stressed/busy/late-nite working, it probably means you’re doing something wrong. Value your time and spend it on the things you value. 
How to think like a programmer
It just means a more effective way to problem solve.
Steps when solving a new problem:
Understand the problem, you can explain it in plain English if you do.
Plan out your solution and use comments. 
Divide - break the problem into smaller problems and connect the dots once you’ve solved those. 
Debug and research when you’re stuck.
The 5 Whys and Hows
http://asq.org/healthcare-use/why-quality/five-whys.html
