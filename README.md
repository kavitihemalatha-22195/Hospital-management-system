# Hospital-management-system

#include <stdio.h>
#include <string.h>

#define MAX 100

struct Patient {
    int id;
    char name[50];
    int age;
    char gender[15];
    char disease[50];
    float bill;
};

struct Patient p[MAX];
int count = 0;

// Add Patient
void addPatient() {
    if (count >= MAX) {
        printf("\nPatient records are full!\n");
        return;
    }

    int id;

    printf("\nEnter Patient ID: ");
    scanf("%d", &id);

    for (int i = 0; i < count; i++) {
        if (p[i].id == id) {
            printf("Patient ID already exists!\n");
            return;
        }
    }

    p[count].id = id;

    printf("Enter Patient Name: ");
    scanf(" %49[^\n]", p[count].name);

    printf("Enter Age: ");
    scanf("%d", &p[count].age);

    printf("Enter Gender: ");
    scanf(" %14[^\n]", p[count].gender);

    printf("Enter Disease: ");
    scanf(" %49[^\n]", p[count].disease);

    printf("Enter Hospital Bill: ");
    scanf("%f", &p[count].bill);

    if (p[count].age < 0 || p[count].bill < 0) {
        printf("Invalid age or bill!\n");
        return;
    }

    count++;

    printf("\nPatient Added Successfully!\n");
}

// Display Patients
void displayPatients() {
    if (count == 0) {
        printf("\nNo Patient Records Found!\n");
        return;
    }

    printf("\n========== PATIENT DETAILS ==========\n");

    for (int i = 0; i < count; i++) {
        printf("\nPatient ID: %d", p[i].id);
        printf("\nName: %s", p[i].name);
        printf("\nAge: %d", p[i].age);
        printf("\nGender: %s", p[i].gender);
        printf("\nDisease: %s", p[i].disease);
        printf("\nHospital Bill: Rs. %.2f\n", p[i].bill);
    }
}

// Search Patient
void searchPatient() {
    int id, found = 0;

    printf("\nEnter Patient ID: ");
    scanf("%d", &id);

    for (int i = 0; i < count; i++) {
        if (p[i].id == id) {
            printf("\nPatient Found!\n");
            printf("Patient ID: %d\n", p[i].id);
            printf("Name: %s\n", p[i].name);
            printf("Age: %d\n", p[i].age);
            printf("Gender: %s\n", p[i].gender);
            printf("Disease: %s\n", p[i].disease);
            printf("Bill: Rs. %.2f\n", p[i].bill);

            found = 1;
            break;
        }
    }

    if (!found) {
        printf("\nPatient Not Found!\n");
    }
}

// Update Patient
void updatePatient() {
    int id, found = 0;

    printf("\nEnter Patient ID: ");
    scanf("%d", &id);

    for (int i = 0; i < count; i++) {
        if (p[i].id == id) {

            printf("Enter New Name: ");
            scanf(" %49[^\n]", p[i].name);

            printf("Enter New Age: ");
            scanf("%d", &p[i].age);

            printf("Enter New Gender: ");
            scanf(" %14[^\n]", p[i].gender);

            printf("Enter New Disease: ");
            scanf(" %49[^\n]", p[i].disease);

            printf("Enter New Bill: ");
            scanf("%f", &p[i].bill);

            if (p[i].age < 0 || p[i].bill < 0) {
                printf("Invalid age or bill!\n");
                return;
            }

            printf("\nPatient Updated Successfully!\n");
            found = 1;
            break;
        }
    }

    if (!found) {
        printf("\nPatient Not Found!\n");
    }
}

// Delete Patient
void deletePatient() {
    int id, found = 0;

    printf("\nEnter Patient ID: ");
    scanf("%d", &id);

    for (int i = 0; i < count; i++) {
        if (p[i].id == id) {

            for (int j = i; j < count - 1; j++) {
                p[j] = p[j + 1];
            }

            count--;

            printf("\nPatient Deleted Successfully!\n");
            found = 1;
            break;
        }
    }

    if (!found) {
        printf("\nPatient Not Found!\n");
    }
}

// Generate Bill
void generateBill() {
    int id, found = 0;

    printf("\nEnter Patient ID: ");
    scanf("%d", &id);

    for (int i = 0; i < count; i++) {
        if (p[i].id == id) {
            printf("\n========== HOSPITAL BILL ==========\n");
            printf("Patient Name: %s\n", p[i].name);
            printf("Patient ID: %d\n", p[i].id);
            printf("Disease: %s\n", p[i].disease);
            printf("Total Bill: Rs. %.2f\n", p[i].bill);
            printf("===================================\n");

            found = 1;
            break;
        }
    }

    if (!found) {
        printf("\nPatient Not Found!\n");
    }
}

// Main Function
int main() {
    int choice;

    do {
        printf("\n====================================");
        printf("\n      HOSPITAL MANAGEMENT SYSTEM");
        printf("\n====================================");
        printf("\n1. Add Patient");
        printf("\n2. Display Patients");
        printf("\n3. Search Patient");
        printf("\n4. Update Patient");
        printf("\n5. Delete Patient");
        printf("\n6. Generate Bill");
        printf("\n7. Exit");
        printf("\n====================================");

        printf("\nEnter Your Choice: ");

        if (scanf("%d", &choice) != 1) {
            printf("Invalid input! Enter a number.\n");
            while (getchar() != '\n');
            continue;
        }

        switch (choice) {
            case 1:
                addPatient();
                break;

            case 2:
                displayPatients();
                break;

            case 3:
                searchPatient();
                break;

            case 4:
                updatePatient();
                break;

            case 5:
                deletePatient();
                break;

            case 6:
                generateBill();
                break;

            case 7:
                printf("\nThank You for Using Hospital Management System!\n");
                break;

            default:
                printf("\nInvalid Choice! Please Try Again.\n");
        }

    } while (choice != 7);

    return 0;
}
