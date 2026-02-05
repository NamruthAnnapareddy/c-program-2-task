# c-program-2-task
of codetech it solutions
#include <stdio.h>
#include <stdlib.h>

/* Definition of a node */
struct Node {
    int data;
    struct Node *next;
};

/* Function declarations */
struct Node* insertAtBeginning(struct Node *head, int data);
struct Node* deleteNode(struct Node *head, int key);
void traverseList(struct Node *head);

int main() {
    struct Node *head = NULL;
    int choice, value;

    while (1) {
        printf("\n--- Singly Linked List Menu ---\n");
        printf("1. Insert at Beginning\n");
        printf("2. Delete a Node\n");
        printf("3. Traverse List\n");
        printf("4. Exit\n");
        printf("Enter your choice: ");
        scanf("%d", &choice);

        switch (choice) {
            case 1:
                printf("Enter value to insert: ");
                scanf("%d", &value);
                head = insertAtBeginning(head, value);
                break;

            case 2:
                printf("Enter value to delete: ");
                scanf("%d", &value);
                head = deleteNode(head, value);
                break;

            case 3:
                traverseList(head);
                break;

            case 4:
                printf("Exiting program.\n");
Output:-
Linked List: 30 -> 20 -> 10 -> NULL
Node deleted successfully.
Linked List: 30 -> 10 -> NULL
