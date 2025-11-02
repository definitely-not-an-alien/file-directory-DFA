# File Directory Automaton
File directories can be seen as a programming language:
- Each folder acts as a node
- To input, place `input.txt` in the initial folder
- To output at a particulat node, place `output.txt` in the folder
- 2 types of nodes:
  - Single character folder name: matching
    - Program enters the folder if the current character in the input file matches the folder name
  - `-[name]`: function
    - Used for aliases and redirects to a node, program enters the folder if it encounters it after all other matchings have failed in the directory
- Program terminates after all characters in the initial folder have been matched or no further actions can be taken (whichever comes first)

# Usage
(work in progress)
