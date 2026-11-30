# net2300-array

**1. What do standard variables store compared to arrays in shell scripts?**

- A) Single data elements
- B) Key-value pairs only
- C) Command outputs only
- D) Multiple files

**2. At what index do indexed arrays in shell scripts start by default?**

- A) 0
- B) 1
- C) -1
- D) 2

**3. How are elements separated when initializing a standard indexed array in Bash?**

- A) Space
- B) Comma
- C) Semicolon
- D) Colon

**4. Given array_2=(10,20,30,40), what is treated as the first element (index 0)?**

- A) 10,20,30,40
- B) 10
- C) 20
- D) 40

**5. Which syntax executes the command ls *sh and captures its output into array_4?**

- A) array_4=($(ls *sh))
- B) array_4=(ls *sh)
- C) array_4=${ls *sh}
- D) array_4=[$(ls *sh)]

**6. Which expression accesses the last element of an array in Bash?**

- A) array[-1]
- B) array[0]
- C) array[*]
- D) array[@]

**7. Given array_1=(123 234 345 456), what does $(array_1[@]:1:3) return?**

- A) 234 345 456
- B) 123 234 345
- C) 234 345
- D) 345 456

**8. Which prefix tells Bash to return the keys (indices) of an array rather than its values?**

- A) !
- B) #
- C) @
- D) *

**9. Given array_1=(11 22 33 44 55 66), what does $(!array_1[@]) output?**

- A) 0 1 2 3 4 5
- B) 1 2 3 4 5 6
- C) 11 22 33 44 55 66
- D) 6

**10. How do you get the total item count (length) of the fruits array?**

- A) ${#fruits[@]}
- B) ${!fruits[@]}
- C) ${fruits[-1]}
- D) ${#fruits[0]}

**11. Which command removes only the element at index 1 from array_1?**

- A) unset array_1[1]
- B) unset array_1
- C) delete array_1[1]
- D) remove array_1[1]

**12. Which flag must be used with declare to explicitly create an associative array?**

- A) -A
- B) -a
- C) -d
- D) -s

**13. How do you access the value associated with the key "France" in the associative array capitals?**

- A) ${capitals["France"]}
- B) $capitals["France"]
- C) ${!capitals["France"]}
- D) ${#capitals["France"]}

**14. What does the cut command do in Unix/Linux?**

- A) Extracts sections from each line of input
- B) Replaces characters across multiple files
- C) Deletes duplicate lines from a file
- D) Displays system load averages

**15. Which option for the cut command specifies a delimiter for fields?**

- A) -d
- B) -f
- C) -c
- D) -b

**16. Which command extracts the 1st and 3rd colon-separated fields from /etc/passwd?**

- A) cut -d ':' -f 1,3 /etc/passwd
- B) cut -c 1,3 /etc/passwd
- C) cut -d ':' -c 1,3 /etc/passwd
- D) cut -b 1-3 /etc/passwd

**17. What does echo "hello" | tr 'a-z' 'A-Z' output?**

- A) HELLO
- B) hello
- C) Hello
- D) h-e-l-l-o

**18. Which tr option deletes specified characters from input?**

- A) -d
- B) -s
- C) -c
- D) -f

**19. What does echo "too   many    spaces" | tr -s ' ' produce?**

- A) too many spaces
- B) too   many    spaces
- C) toomany spaces
- D) too_many_spaces

