Welcome to the Finders-Keepers-for-FCC wiki!

I hope it'll help you.<br>
This is a simple solution made by me. And the very first Git document for me, so... don't be harsh on me, ok? :)
P.S. And I think this is the first time I used the javaScript **functional** language the way I should... without even thinking about it. - A function in a function - **JS is an amazing language!!!**

# **The assignment:**
Create a function that looks through an array (first argument) and returns the first element in the array that passes a truth test (second argument).

## **Given Code to start with:**

`function findElement(arr, func) {`<br>
  `var num = 0;`<br>
  `return num;`<br>
`}`<br>

findElement([1, 2, 3, 4], function(num){ return num % 2 === 0; });

## **My solution:**

The Idea of the code is that I use .map() to go through the array. I give it a condition that it should search for - **func**. So if it finds the value in array that fits the condition it returns **true**, if it doesn't, it returns **false**.<br>
Then I use .indexOf(), and go through the Array **a** looking for **true** values. Then .indexOf() returns the Index(_the position_) of each **true** value in the Array. And then it goes through a simple loop that says - if **a** is true, then return the value in **arr** Array.<br>

`function findElement(arr, func) {`<br>
  `var a = arr.map(func);`<br>
  `var correct = a.indexOf(true);`<br>
	`if (a){`<br>
  `return arr[correct];`<br>
  `}`<br>
`}`<br>


