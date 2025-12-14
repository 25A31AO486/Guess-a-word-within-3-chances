# Guess-a-word-within-3-chances
#include<stdio.h>
#include<string.h>
int main()
{
    int chance;
    printf ("\n enter the chance:");
    scanf("%d",&chance);
    char s[50];
    printf ("\n the original word is :");
    scanf("%s",&s);
    switch (chance)
    {
        case 1:if("what has an eye but cannot see. who am I? ")
            printf ("\n fire");
            {
               if(strcmp("fire", s) ==0) 
                 printf ("\n the word is correctly guessed");
                else
                  printf ("\n the word is wrongly guessed");
            }
            break;
        case  2:if("i am sharp, but I have no edge. I have a point, but I make no argument. I pass through things but leave them connected. who am I? ")
            printf("\n map");
            {
                if(strcmp("map",s)==0) 
                  printf ("\n the word is correctly guessed");
                else
                  printf("\n the word is wrongly guessed");
            }
            break;
        case 3:if("i am often searched for in  haystack")
            printf ("\n needle");
            {
                if(strcmp("needle",s)==0)
                   printf ("\n the word is correctly guessed");
                else
                  printf ("\n the word is wrongly guessed");
            }
                break;
        default:printf ("\n None");
                break;
    }
    return 0;
}
