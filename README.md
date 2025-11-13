#include <stdio.h>
#include <string.h>

#define MAX 100

struct Guest {
    char name[50];
    char contact[20];
};

struct Room {
    int roomNumber;
    char type[20];
    float price;
    int isAvailable;
};

struct Reservation {
    int reservationID;
    struct Guest guest;
    struct Room room;
    int nights;
    float totalAmount;
};

void loadFromFile(struct Reservation reservations[], int *count) {
    FILE *fp = fopen("reservations.txt", "r");
    if (fp == NULL) {
        *count = 0;
        return;
    }

    while (fscanf(fp, "%d|%[^|]|%[^|]|%d|%[^|]|%f|%d|%f\n",
                  &reservations[*count].reservationID,
                  reservations[*count].guest.name,
                  reservations[*count].guest.contact,
                  &reservations[*count].room.roomNumber,
                  reservations[*count].room.type,
                  &reservations[*count].room.price,
                  &reservations[*count].nights,
                  &reservations[*count].totalAmount) == 8) {
        reservations[*count].room.isAvailable = 0;
        (*count)++;
    }

    fclose(fp);
}

void saveToFile(struct Reservation reservations[], int count) {
    FILE *fp = fopen("reservations.txt", "w");
    for (int i = 0; i < count; i++) {
        fprintf(fp, "%d|%s|%s|%d|%s|%.2f|%d|%.2f\n",
                reservations[i].reservationID,
                reservations[i].guest.name,
                reservations[i].guest.contact,
                reservations[i].room.roomNumber,
                reservations[i].room.type,
                reservations[i].room.price,
                reservations[i].nights,
                reservations[i].totalAmount);
    }
    fclose(fp);
}

float calculateTotal(float price, int nights) {
    return price * nights;
}

void displayAvailableRooms(struct Reservation reservations[], int count) {
    printf("\nAvailable Rooms:\n");
    int found = 0;
    for (int i = 101; i <= 110; i++) {
        int available = 1;
        for (int j = 0; j < count; j++) {
            if (reservations[j].room.roomNumber == i && reservations[j].room.isAvailable == 0) {
                available = 0;
                break;
            }
        }
        if (available) {
            printf("Room %d - Type: Single/Double/Suite - Price: %.2f\n", i, 1500.0 + (i % 3) * 500);
            found = 1;
        }
    }
    if (!found) printf("No rooms available.\n");
}

void bookRoom(struct Reservation reservations[], int *count) {
    struct Reservation r;
    r.reservationID = (*count) + 1;

    printf("Enter Guest Name: ");
    getchar();
    fgets(r.guest.name, sizeof(r.guest.name), stdin);
    r.guest.name[strcspn(r.guest.name, "\n")] = 0;

    printf("Enter Contact Number: ");
    fgets(r.guest.contact, sizeof(r.guest.contact), stdin);
    r.guest.contact[strcspn(r.guest.contact, "\n")] = 0;

    printf("Enter Room Number: ");
    scanf("%d", &r.room.roomNumber);

    for (int i = 0; i < *count; i++) {
        if (reservations[i].room.roomNumber == r.room.roomNumber && reservations[i].room.isAvailable == 0) {
            printf("Room is already booked.\n");
            return;
        }
    }

    printf("Enter Room Type (Single/Double/Suite): ");
    scanf("%s", r.room.type);

    printf("Enter Price per Night: ");
    scanf("%f", &r.room.price);

    printf("Enter Number of Nights: ");
    scanf("%d", &r.nights);

    r.totalAmount = calculateTotal(r.room.price, r.nights);
    r.room.isAvailable = 0;

    reservations[*count] = r;
    (*count)++;

    saveToFile(reservations, *count);

    printf("\nReservation Confirmed!\nReservation ID: %d\nTotal Amount: %.2f\n", r.reservationID, r.totalAmount);
}

void viewReservations(struct Reservation reservations[], int count) {
    printf("\nAll Reservations:\n");
    for (int i = 0; i < count; i++) {
        printf("-------------------------------------------\n");
        printf("Reservation ID: %d\n", reservations[i].reservationID);
        printf("Guest: %s\n", reservations[i].guest.name);
        printf("Contact: %s\n", reservations[i].guest.contact);
        printf("Room: %d (%s)\n", reservations[i].room.roomNumber, reservations[i].room.type);
        printf("Price per Night: %.2f\n", reservations[i].room.price);
        printf("Nights: %d\n", reservations[i].nights);
        printf("Total: %.2f\n", reservations[i].totalAmount);
    }
    printf("-------------------------------------------\n");
}

void cancelReservation(struct Reservation reservations[], int *count) {
    int id;
    printf("Enter Reservation ID to cancel: ");
    scanf("%d", &id);

    int found = 0;
    for (int i = 0; i < *count; i++) {
        if (reservations[i].reservationID == id) {
            for (int j = i; j < *count - 1; j++) {
                reservations[j] = reservations[j + 1];
            }
            (*count)--;
            found = 1;
            break;
        }
    }

    if (found) {
        saveToFile(reservations, *count);
        printf("\nReservation canceled successfully.\n");
    } else {
        printf("\nReservation ID not found.\n");
    }
}

int main() {
    struct Reservation reservations[MAX];
    int count = 0, choice;

    loadFromFile(reservations, &count);

    do {
        printf("\n-------------------------------------------\n");
        printf("     HOTEL ROOM RESERVATION SYSTEM\n");
        printf("-------------------------------------------\n");
        printf("1. Display Available Rooms\n");
        printf("2. Book a Room\n");
        printf("3. View All Reservations\n");
        printf("4. Cancel Reservation\n");
        printf("5. Exit\n");
        printf("-------------------------------------------\n");
        printf("Enter your choice: ");
        scanf("%d", &choice);

        switch (choice) {
            case 1: displayAvailableRooms(reservations, count); break;
            case 2: bookRoom(reservations, &count); break;
            case 3: viewReservations(reservations, count); break;
            case 4: cancelReservation(reservations, &count); break;
            case 5: saveToFile(reservations, count); printf("Exiting...\n"); break;
            default: printf("Invalid choice.\n");
        }
    } while (choice != 5);

    return 0;
}
