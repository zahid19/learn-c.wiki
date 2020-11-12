C language দিয়ে output দেখানোর জন্য যা লিখতে হয় - printf("Hello");

# যেকোনো number দেখানোর জন্য  %d  লিখতে হবে।  যেমন :

`printf("%d",120);     // Output: 120`

# যেকোনো decimal  number দেখানোর জন্য  %f   লিখতে হবে।  যেমন :

`printf("%f",3.5);     // Output: 3.500000`

# যেকোনো text দেখানোর জন্য  %s   লিখতে হবে।  যেমন :

`printf("%s","hello"); // Output: hello`

# নতুন লাইন এ দেখানোর জন্য  \n  লিখতে হবে।  যেমন :

`printf("%s","hello"); // Output: hello`

`printf("\n");         // Output: `

`printf("%s","world"); // Output: world`


# যেকোনো text,number ,decimanl number  একসাথে দেখানোর উপায় :

`printf("%s is %d years old. His CGPA is %f","hasan",20,4.56);`

//OUTPUT: hasan is 20 years old. His CGPA is 4.560000

`printf("%s is %d years old. His CGPA is %0.2f","hasan",20,4.56);`

//OUTPUT: hasan is 20 years old. His CGPA is 4.56


#  text,number ,decimanl number এগুলো variable জমা করে তারপর variable গুলো দেখানোর উপায় :

`char name[] = "hasan";`

`int age = 20 ;`

`float cgpa = 4.56 ;`

`printf("%s is %d years old. His CGPA is %0.2f", name,age,cgpa);`

//OUTPUT: hasan is 20 years old. His CGPA is 4.56

Get Source code of this topic:
https://github.com/zahid19/learn-c/blob/main/practice_print.c

Practice Problem in this website:
https://www.hackerrank.com/challenges/hello-world-c/problem
