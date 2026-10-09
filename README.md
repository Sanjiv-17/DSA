# DSA
#include <stdio.h>
#include <stdlib.h>
#define MAX 20
int stack[MAX];
int TOP =-1;
void push(){
int item;
if(TOP==MAX-1)
    printf("\n\n\t stack overflow");
else{
    printf("\n\n\t enter the element ");
    scanf("%d",&item);
    stack[++TOP]=item;
    printf("\n\n\t%d is pushed into the stack",item);
}
}
void pop(){
int item;
if(TOP==-1)
    printf("\n\n\t stack underflow");
else{
    item=stack[TOP--];
    printf("\n\n\t %d is popped from the stack",item);
}
}
void display(){
int i;
if(TOP==-1)
    printf("\n\n\t stack is empty");
else{
    printf("\n\n\t stack elements are:\n");
    for(i=TOP; i>=0; i--){
        printf("\n\n\t %d",stack[i]);
    }
    printf("\n\n\t TOP=%d",TOP);
}
}
int main(){
int op;
while(1){
    printf("\n\n\t__STACK MENU__");
    printf("\n\n\t 1 ->PUSH");
    printf("\n\n\t 2->POP");
    printf("\n\n\t 3->DISPLAY");
    printf("\n\n\t 4->EXIT");
    printf("\n\n\t ____");
    printf("\n\n\t ENTER YOUR OPTION:");
    scanf ("%d",&op);
    switch(op){
case 1:
    push();
    break;
case 2:
    pop();
    break;
case 3:
    display();
    break;
case 4:
     exit(0);
    break;
default:
        printf("\n\n\t Invaild option");

}
}
return 0;
}
