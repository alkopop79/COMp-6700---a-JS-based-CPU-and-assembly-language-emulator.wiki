Comp is a story of an imaginary 1960's computer. The computer can be programmed in assembly language and the goal is to develop and educational tool to teach how computers work. Keep in mind that as of writing this wiki I've only been learning Javascript and web development for a week and I started this project little more than 24 hours ago. I haven't even found a proper name to the computer! 24/05/2015

Current state: the computer so far has only a few instructions:

* LDA:n = load 'n' to register A
* LDB:n = load 'n' to register B 
* INC:n = increment register A or B ('INC:B')
* CMP = compare register A and B and set the flag F1 to '1'
* ADD = add the content of register A and B and move the result to ACCU
* JMP:n = jump to instruction 'n' 