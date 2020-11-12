C language দিয়ে output দেখানোর জন্য যা লিখতে হয় - printf("Hello");

1. show real number output on screen

`printf("%d",120);     // Output: 120`

2. show deciman number output on screen

`printf("%f",3.5);     // Output: 3.500000`

3. show text

`printf("%s","hello"); // Output: hello`

3. show text with newline

`printf("%s","hello"); // Output: hello`

`printf("\n");         // Output: `

`printf("%s","world"); // Output: world`


4. show number and decimal and text

`printf("%s is %d years old. His CGPA is %f","hasan",20,4.56);`

//OUTPUT: hasan is 20 years old. His CGPA is 4.560000

`printf("%s is %d years old. His CGPA is %0.2f","hasan",20,4.56);`

//OUTPUT: hasan is 20 years old. His CGPA is 4.56


5. save value to variable and print variable

`char name[] = "hasan";`

`int age = 20 ;`

`float cgpa = 4.56 ;`

`printf("%s is %d years old. His CGPA is %0.2f", name,age,cgpa);`

//OUTPUT: hasan is 20 years old. His CGPA is 4.56


Practice Problem in this website:
https://www.hackerrank.com/challenges/hello-world-c/problem
