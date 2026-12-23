#include <stdio.h>
#include <string.h>
#include <dirent.h>
#include <stdlib.h>

// Simulate ls command
void ls()
{
    DIR *d;
    struct dirent *dir;

    d = opendir(".");

    if (d == NULL)
    {
        printf("Cannot open directory\n");
        return;
    }

    printf("\nFiles in current directory:\n");

    while ((dir = readdir(d)) != NULL)
    {
        if (strcmp(dir->d_name, ".") != 0 &&
            strcmp(dir->d_name, "..") != 0)
        {
            printf("%s\n", dir->d_name);
        }
    }

    closedir(d);
}

// Simulate cp command
void cp(char source[], char destination[])
{
    FILE *src, *dest;
    char ch;

    src = fopen(source, "r");

    if (src == NULL)
    {
        printf("Source file not found\n");
        return;
    }

    dest = fopen(destination, "w");

    if (dest == NULL)
    {
        printf("Cannot create destination file\n");
        fclose(src);
        return;
    }

    while ((ch = fgetc(src)) != EOF)
    {
        fputc(ch, dest);
    }

    fclose(src);
    fclose(dest);

    printf("File copied successfully\n");
}

// Simulate grep command
void grep(char word[], char filename[])
{
    FILE *fp;
    char line[500];

    fp = fopen(filename, "r");

    if (fp == NULL)
    {
        printf("File not found\n");
        return;
    }

    while (fgets(line, sizeof(line), fp))
    {
        if (strstr(line, word) != NULL)
        {
            printf("%s", line);
        }
    }

    fclose(fp);
}

// Simulate touch command
void touch(char filename[])
{
    FILE *fp = fopen(filename, "a");

    if (fp == NULL)
    {
        printf("File creation failed\n");
        return;
    }

    fclose(fp);
    printf("File created successfully\n");
}

// Simulate cat command
void cat(char filename[])
{
    FILE *fp;
    char ch;

    fp = fopen(filename, "r");

    if (fp == NULL)
    {
        printf("File not found\n");
        return;
    }

    while ((ch = fgetc(fp)) != EOF)
    {
        putchar(ch);
    }

    fclose(fp);
}

int main()
{
    int choice;
    char source[100], destination[100];
    char word[100], filename[100];

    while (1)
    {
        printf("\n===== UNIX COMMAND SIMULATION =====\n");
        printf("1. ls\n");
        printf("2. cp\n");
        printf("3. grep\n");
        printf("4. touch\n");
        printf("5. cat\n");
        printf("6. Exit\n");

        printf("Enter your choice: ");
        scanf("%d", &choice);

        switch (choice)
        {
            case 1:
                ls();
                break;

            case 2:
                printf("Enter source filename: ");
                scanf("%99s", source);

                printf("Enter destination filename: ");
                scanf("%99s", destination);

                cp(source, destination);
                break;

            case 3:
                printf("Enter word to search: ");
                scanf("%99s", word);

                printf("Enter filename: ");
                scanf("%99s", filename);

                grep(word, filename);
                break;

            case 4:
                printf("Enter filename: ");
                scanf("%99s", filename);

                touch(filename);
                break;

            case 5:
                printf("Enter filename: ");
                scanf("%99s", filename);

                cat(filename);
                break;

            case 6:
                printf("Program terminated.\n");
                return 0;

            default:
                printf("Invalid choice\n");
        }
    }

    return 0;
}
