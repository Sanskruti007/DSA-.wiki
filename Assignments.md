# Assignments
## Assignment 1
The codes of assignment 1 are added in the drive link given below.
### [Assignment1_245_01fe20bec095](https://drive.google.com/drive/folders/1P27hkIRZ4Iu-FQrknnHj-tjOMRywUoNX?usp=sharing)
## Assignment 2
### 1] Book details
```
#include<stdio.h>
#include<stdlib.h>
#include<string.h>
typedef struct book
{
    int ISBN;
    char name[40];
    char author[40];
}t;
void read(t det[40],int n)
{
    int i;
    for(i=0;i<n;i++)
    { 
        printf("Input the details of book %d=",i+1);
        scanf("%d %s %s",&det[i].ISBN,det[i].name,det[i].author);
    }
}
void display(t det[40],int n)
{
    int i;
    for(i=0;i<n;i++)
    {
        printf("ISBN=%d\n",det[i].ISBN);
        printf("Name=%s\n",det[i].name);
        printf("Author=%s\n",det[i].author);
    }
}
void sort(t det[40],int n)
{
    int i,j;
    t temp;
    for(j=0;j<n-1;j++)
    {
        for(i=0;i<n-j-1;i++)
        {
            if(det[i].ISBN>det[i+1].ISBN)
               {
                    temp=det[i];
                    det[i]=det[i+1];
                    det[i+1]=temp;
                }
        }

    }
    display(det,n);
}
void search(t det[40],int n)
{
    int i,key;
    printf("The ISBN to be found=");
    scanf("%d",&key);
    for(i=0;i<n;i++)
    {
        if(det[i].ISBN==key)
        {
            printf("ISBN=%d\n",det[i].ISBN);
            printf("Name=%s\n",det[i].name);
            printf("Author=%s\n",det[i].author);
        }
    }
}
int main()
{
    t det[40];
    int n;
    printf("input the number of books=");
    scanf("%d",&n);
    read(det,n);
    sort(det,n);
    search(det,n);

}
```
### 2] Movie details
```

#include<stdio.h>
#include<stdlib.h>
typedef struct movie
{
char movie_title[40];
char producer[20];
char director[20];
char pr_house[30];
int release_year;
}M;
M m[5];
void read(M m[5],int n);
void sort(M m[5],int n);
void director(M m[5],int n);
void producer(M m[5],int n);
void display(M m[5],int n);
main()
{
int n;
M m[5];
printf("Enter number of movies\n");
scanf("%d",&n);
read(m,n);
printf("Details of directors\n");
director(m,n);
printf("Details of producers\n");
producer(m,n);
printf("Release years in the ascending order\n");
sort(m,n);
display(m,n);

}
void read(M m[5],int n)
{
int i;
for(i=0;i<n;i++)
{
printf("Enter the movie title\n");
scanf("%s",m[i].movie_title);
printf("Enter the director of the movie\n");
scanf("%s",m[i].director);
printf("Enter the name of producer\n");
scanf("%s",m[i].producer);
printf("Enter the production house\n");
scanf("%s",m[i].pr_house);
printf("Enter the released year\n");
scanf("%d",&m[i].release_year);
}}
void display(M m[5],int n)
{
    int i;
    for(i=0;i<n;i++)
    {
        printf("Movie:%s\n",m[i].movie_title);
         printf("producer:%s\n",m[i].producer);
         printf("production house:%s\n",m[i].pr_house);
                 printf("Director:%s\n",m[i].director);
                     printf("Released year:%d\n",m[i].release_year);


    }
}
void director(M m[5],int n)
{int i;
for(i=0;i<n;i++)
{
printf("Entered movie directors:%s\n",m[i].director);
}
}
void producer(M m[5],int n)
{
int i;
for(i=0;i<n;i++)
{
printf("producers:%s\n",m[i].producer);
}}
void sort(M m[5],int n)
{
    int i,j;
    M swap;
    for(i=0;i<n-1;i++)
    {
        for(j=0;j<n-1;j++)
        {
            if(m[j].release_year>m[j+1].release_year)
            {
                swap=m[j];
                m[j]=m[j+1];
                m[j+1]=m[j];
            }
        }

    }

display(m,n);
}
```
### 3] ODI Rank
```
# include<stdio.h>
typedef struct cricket_player{
char player_name[20];
char team_name[20];
int ODI_rank;
}PLR;
PLR p[100];
void read(PLR p[100],int n);
void display(PLR p[100],int n);
void ODI(PLR p[100],int n);
void sort(PLR p[100],int n);
main()
{
    PLR p[100];
    int n;
    printf("Enter number of players");
    scanf("%d",&n);
read(p,n);
display(p,n);
sort(p,n);

}
void read(PLR p,int n)s
{int i;
for(i=0;i<n;i++)
{
printf("\nEnter player name");
scanf("%s",p[i].player_name);
printf("\nenter team_name");
scanf("%s",p[i].team_name);
printf("\nenter ODI _rank");
scanf("%d",&p[i].ODI_rank);
}

}
void display(PLR p1)
{
printf("Player name:%s\n",p1.player_name);
    printf("Team name:%s\n",p1.team_name);
    printf("ODI rank:%d\n",p1.ODI_rank);
}

void sort(PLR p[100],int n)
{
    int i,j;
    PLR swap;
    for(i=0;i<n-1;i++)
    {
        for(j=0;j<n-1;j++)
        {
            if(p[j].ODI_rank>p[j+1].ODI_rank)
            {
                swap=p[j];
                p[j]=p[j+1];
                p[j+1]=p[j];
            }
        }

    }

display(p);
}



```
### 4] Metro token
```
#include<stdio.h>
typedef struct metro_ticket
{
    char from[20];
    char to[20];
    float ticket_price;
}MT;
MT m[5];
void read(MT m[5],int n);
void display_from(MT m[5],int n);
void display_to(MT m[5],int n);
main()
{
    int n;
    MT m[5];
    printf("Enter number of tickets\n");
    scanf("%d",&n);
    read(m,n);
    printf("Details of starting points of the passengers\n");
    display_from(m,n);
    printf("Passenger details: Their Destiny\n");
    display_to(m,n);
}
void read(MT m[5],int n)
{
    int i;
    for(i=0;i<n;i++)
    {
        printf("Enter your starting point\n");
        scanf("%s",m[i].from);
        printf("Enter your destiny\n");
        scanf("%s",m[i].to);
        printf("Enter the ticket price");
        scanf("%f",&m[i].ticket_price);
    }
}
void display_from(MT m[5],int n)
{
    int i;
    for(i=0;i<n;i++)
    {
        printf("Starting point:%s\n",m[i].from);
    }
}
void display_to(MT m[5],int n)
{
    int i;
    for(i=0;i<n;i++)
    {
        printf("Destiny:%s\n",m[i].to);
    }
}

