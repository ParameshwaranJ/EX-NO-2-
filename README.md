## EX. NO:2 IMPLEMENTATION OF PLAYFAIR CIPHER

 

## AIM:
 

 

To write a C program to implement the Playfair Substitution technique.

## DESCRIPTION:

The Playfair cipher starts with creating a key table. The key table is a 5×5 grid of letters that will act as the key for encrypting your plaintext. Each of the 25 letters must be unique and one letter of the alphabet is omitted from the table (as there are 25 spots and 26 letters in the alphabet).

To encrypt a message, one would break the message into digrams (groups of 2 letters) such that, for example, "HelloWorld" becomes "HE LL OW OR LD", and map them out on the key table. The two letters of the diagram are considered as the opposite corners of a rectangle in the key table. Note the relative position of the corners of this rectangle. Then apply the following 4 rules, in order, to each pair of letters in the plaintext:
1.	If both letters are the same (or only one letter is left), add an "X" after the first letter
2.	If the letters appear on the same row of your table, replace them with the letters to their immediate right respectively
3.	If the letters appear on the same column of your table, replace them with the letters immediately below respectively
4.	If the letters are not on the same row or column, replace them with the letters on the same row respectively but at the other pair of corners of the rectangle defined by the original pair.
## EXAMPLE:
![image](https://github.com/Hemamanigandan/EX-NO-2-/assets/149653568/e6858d4f-b122-42ba-acdb-db18ec2e9675)

 

## ALGORITHM:

STEP-1: Read the plain text from the user.
STEP-2: Read the keyword from the user.
STEP-3: Arrange the keyword without duplicates in a 5*5 matrix in the row order and fill the remaining cells with missed out letters in alphabetical order. Note that ‘i’ and ‘j’ takes the same cell.
STEP-4: Group the plain text in pairs and match the corresponding corner letters by forming a rectangular grid.
STEP-5: Display the obtained cipher text.




# Program:
```
#include <stdio.h>
#include <string.h>
#include <ctype.h>

char matrix[5][5];

/* Build the 5x5 key matrix from the keyword (I and J share a cell) */
void generateMatrix(char key[]) {
    int used[26] = {0};
    int row = 0, col = 0;
    char k[100];
    int n = 0;

    /* clean keyword: uppercase letters only, J -> I */
    for (int i = 0; key[i]; i++) {
        if (isalpha((unsigned char)key[i])) {
            char c = toupper((unsigned char)key[i]);
            if (c == 'J') c = 'I';
            k[n++] = c;
        }
    }
    /* append the whole alphabet so leftover letters fill the rest */
    for (char c = 'A'; c <= 'Z'; c++)
        if (c != 'J') k[n++] = c;

    for (int i = 0; i < n; i++) {
        int idx = k[i] - 'A';
        if (!used[idx]) {
            used[idx] = 1;
            matrix[row][col++] = k[i];
            if (col == 5) { col = 0; row++; }
        }
    }
}

void findPosition(char c, int *r, int *col) {
    if (c == 'J') c = 'I';
    for (int i = 0; i < 5; i++)
        for (int j = 0; j < 5; j++)
            if (matrix[i][j] == c) { *r = i; *col = j; return; }
}

/* Prepare plaintext: uppercase, J->I, split into digraphs, insert X for double letters, pad odd length */
int prepareText(char text[], char out[]) {
    char clean[200];
    int n = 0, m = 0;

    for (int i = 0; text[i]; i++) {
        if (isalpha((unsigned char)text[i])) {
            char c = toupper((unsigned char)text[i]);
            if (c == 'J') c = 'I';
            clean[n++] = c;
        }
    }
    for (int i = 0; i < n; i++) {
        out[m++] = clean[i];
        if (i + 1 < n) {
            if (clean[i] == clean[i + 1]) {
                out[m++] = 'X';          /* same letters: insert X */
            } else {
                out[m++] = clean[++i];
            }
        }
    }
    if (m % 2 != 0) out[m++] = 'X';       /* odd length: pad with X */
    out[m] = '\0';
    return m;
}

void encrypt(char text[], char cipher[]) {
    int len = strlen(text);
    for (int i = 0; i < len; i += 2) {
        int r1, c1, r2, c2;
        findPosition(text[i], &r1, &c1);
        findPosition(text[i + 1], &r2, &c2);

        if (r1 == r2) {                    /* same row: take letter to the right */
            cipher[i]     = matrix[r1][(c1 + 1) % 5];
            cipher[i + 1] = matrix[r2][(c2 + 1) % 5];
        } else if (c1 == c2) {             /* same column: take letter below */
            cipher[i]     = matrix[(r1 + 1) % 5][c1];
            cipher[i + 1] = matrix[(r2 + 1) % 5][c2];
        } else {                           /* rectangle: swap columns */
            cipher[i]     = matrix[r1][c2];
            cipher[i + 1] = matrix[r2][c1];
        }
    }
    cipher[len] = '\0';
}

int main() {
    char plain[100], key[100], prepared[250], cipher[250];

    printf("Enter the plain text: ");
    fgets(plain, sizeof(plain), stdin);
    printf("Enter the keyword: ");
    fgets(key, sizeof(key), stdin);

    generateMatrix(key);

    printf("\nKey matrix:\n");
    for (int i = 0; i < 5; i++) {
        for (int j = 0; j < 5; j++)
            printf("%c ", matrix[i][j]);
        printf("\n");
    }

    prepareText(plain, prepared);
    printf("\nPrepared text : %s\n", prepared);

    encrypt(prepared, cipher);
    printf("Cipher text   : %s\n", cipher);
    return 0;
}
```



# Output:
<img width="606" height="506" alt="image" src="https://github.com/user-attachments/assets/f6a12108-f072-438a-8016-bee997bfb2b0" />

