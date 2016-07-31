Welcome to the Finders-Keepers-for-FCC wiki!

This is a simple solution made by me. And the very first Git document for me, so... don't be harsh on me, ok? :)

# **The assignment:**
Create a function that looks through an array (first argument) and returns the first element in the array that passes a truth test (second argument).

**Given Code to start with:**

`function findElement(arr, func) {`
  `var num = 0;`
  `return num;`
`}`

`findElement([1, 2, 3, 4], function(num){ return num % 2 === 0; });`

**My solution:**

`function findElement(arr, func) {`
  `var a = arr.map(func);`
  `var correct = a.indexOf(true);`
	`if (a){`
  `return arr[correct];`
  `}`
`}`


