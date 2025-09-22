# dynamic_memory_allocation
dynamic_memory_allocation
# Student Record Management in C++ (Dynamic Memory Allocation)

## 📌 Overview

This program manages student records using **dynamic memory allocation** in C++.  
It supports:
- Creating multiple student records dynamically.
- Assigning random names, classes, cities, and branch.
- Searching records by **Roll Number** or **Name**.
- Printing all records.
- Exiting the program.

---

## 📌 Algorithm

1. Start.  
2. Input the number of student records **n_VNK**.  
3. Dynamically allocate memory for **st_VNK[n_VNK]**.  
4. Assign random values to `name_VNK`, `class_VNK`, `city_VNK`, and fixed branch `branch_VNK`.  
5. Assign **roll numbers** sequentially starting from 1.  
6. Print all student records.  
7. Loop until user chooses to exit:  
   - Option 1: Search by **Roll Number** → Print matching record.  
   - Option 2: Search by **Name** → Print matching record.  
   - Option 3: Print all records.  
   - Option 4: Exit program.  
   - Invalid choice → Prompt again.  
8. Free dynamically allocated memory.  
9. End.

---


## 📌 Pseudocode
START

Input number of students (n_VNK)

Allocate st_VNK[n_VNK]

FOR i_VNK = 0 to n_VNK-1
Assign random name_VNK from names array
Assign random class_VNK from classes array
Assign random city_VNK from cities array
Assign branch_VNK = "Computer Engineering"
Assign roll_no_VNK = i_VNK + 1
END FOR

Print all student records

WHILE True
Print menu
Input choice_VNK

SWITCH choice_VNK
CASE 1:
Input target_rollNo_VNK
FOR i_VNK = 0 to n_VNK-1
IF st_VNK[i_VNK].roll_no_VNK == target_rollNo_VNK
Print student record
CASE 2:
Input target_name_VNK
FOR i_VNK = 0 to n_VNK-1
IF st_VNK[i_VNK].name_VNK == target_name_VNK
Print student record
CASE 3:
Print all student records
CASE 4:
Exit program
DEFAULT:
Print "Enter correct choice!"
END WHILE

Free st_VNK memory

END


---

## 📌 Dry Run Example

Input:

Number of students: 3

Randomly generated records:

Roll No	Name	Class	Branch	City
1	Abir	SY	Computer Engineering	Pune
2	Priya	TY	Computer Engineering	Nashik
3	Rohan	B.TECH	Computer Engineering	Mumbai

### Menu Operations:

1. **Search by Roll No = 2**  
   Output: Priya's record  

2. **Search by Name = Rohan**  
   Output: Rohan's record  

3. **Print all records**  
   Output: Prints all 3 records  

4. **Exit**  
   Program terminates.

---

## 📌 C++ Program

```cpp
#include <iostream>
#include <cstdlib>
#include <cstring>
#include <ctime>

using namespace std;

#define NAME_LEN_VNK 50
#define CLASS_LEN_VNK 50
#define CITY_LEN_VNK 50
#define BRANCH_LEN_VNK 50

struct Student_VNK {
    char name_VNK[NAME_LEN_VNK];
    char class_VNK[CLASS_LEN_VNK];
    char city_VNK[CITY_LEN_VNK];
    char branch_VNK[BRANCH_LEN_VNK];
    int roll_no_VNK;
};

int main() {
    srand(time(0));
    int n_VNK, choice_VNK;

    cout << "Enter the number of student records you want: ";
    cin >> n_VNK;

    Student_VNK* st_VNK = new Student_VNK[n_VNK];

    const char* names_VNK[] = { "Abir","Aarav","Isha","Rohan","Priya","Vikas","Neha","Sahil","Anaya","Dev","Kriti",
        "Mira","Kabir","Tanvi","Yash","Riya","Arjun","Asha","Nikhil","Pooja","Kunal","Vishal","Amir","Sharukh","Salman","Mrunal","Kirti" };
    int name_size_VNK = sizeof(names_VNK)/sizeof(names_VNK[0]);

    const char* classes_VNK[] = { "SY","TY","B.TECH" };
    int class_size_VNK = sizeof(classes_VNK)/sizeof(classes_VNK[0]);

    const char* cities_VNK[] = { "Amravati","Akola","Nagar","Pune","Mumbai","Nashik","Nagpur","Aurangabad","Thane","Satara","Solapur","Kolhapur","Nanded" };
    int city_size_VNK = sizeof(cities_VNK)/sizeof(cities_VNK[0]);

    const char* branches_VNK = "Computer Engineering";

    for(int i_VNK=0; i_VNK<n_VNK; i_VNK++) {
        strcpy(st_VNK[i_VNK].name_VNK, names_VNK[rand() % name_size_VNK]);
        strcpy(st_VNK[i_VNK].class_VNK, classes_VNK[rand() % class_size_VNK]);
        strcpy(st_VNK[i_VNK].city_VNK, cities_VNK[rand() % city_size_VNK]);
        strcpy(st_VNK[i_VNK].branch_VNK, branches_VNK);
        st_VNK[i_VNK].roll_no_VNK = i_VNK + 1;
    }

    cout << "\n-----------------ALL RECORDS-----------------\n\n";
    for(int i_VNK=0; i_VNK<n_VNK; i_VNK++) {
        cout << "Name: " << st_VNK[i_VNK].name_VNK 
             << " || Roll No: " << st_VNK[i_VNK].roll_no_VNK
             << " || Class: " << st_VNK[i_VNK].class_VNK
             << " || Branch: " << st_VNK[i_VNK].branch_VNK
             << " || City: " << st_VNK[i_VNK].city_VNK << "\n\n";
    }

    while(true) {
        cout << "\n----------FIND BY----------\n\n";
        cout << " 1)Roll No\n 2)Name\n 3)Print all records\n 4)Exit\n";
        cout << "\n------------------------------\n\n";
        cout << "Enter your choice: ";
        cin >> choice_VNK;

        switch(choice_VNK) {
            case 1: {
                int target_rollNo_VNK;
                cout << "\nEnter the roll number you want to search: ";
                cin >> target_rollNo_VNK;
                for(int i_VNK=0; i_VNK<n_VNK; i_VNK++){
                    if(st_VNK[i_VNK].roll_no_VNK == target_rollNo_VNK) {
                        cout << "Name: " << st_VNK[i_VNK].name_VNK 
                             << " || Roll No: " << st_VNK[i_VNK].roll_no_VNK
                             << " || Class: " << st_VNK[i_VNK].class_VNK
                             << " || Branch: " << st_VNK[i_VNK].branch_VNK
                             << " || City: " << st_VNK[i_VNK].city_VNK << "\n\n";
                    }
                }
                break;
            }
            case 2: {
                char target_name_VNK[NAME_LEN_VNK];
                cout << "Enter the name you want to search (case sensitive!!): ";
                cin >> target_name_VNK;
                for(int i_VNK=0; i_VNK<n_VNK; i_VNK++){
                    if(strcmp(st_VNK[i_VNK].name_VNK, target_name_VNK) == 0){
                        cout << "Name: " << st_VNK[i_VNK].name_VNK 
                             << " || Roll No: " << st_VNK[i_VNK].roll_no_VNK
                             << " || Class: " << st_VNK[i_VNK].class_VNK
                             << " || Branch: " << st_VNK[i_VNK].branch_VNK
                             << " || City: " << st_VNK[i_VNK].city_VNK << "\n\n";
                    }
                }
                break;
            }
            case 3: {
                for(int i_VNK=0; i_VNK<n_VNK; i_VNK++) {
                    cout << "Name: " << st_VNK[i_VNK].name_VNK 
                         << " || Roll No: " << st_VNK[i_VNK].roll_no_VNK
                         << " || Class: " << st_VNK[i_VNK].class_VNK
                         << " || Branch: " << st_VNK[i_VNK].branch_VNK
                         << " || City: " << st_VNK[i_VNK].city_VNK << "\n\n";
                }
                break;
            }
            case 4:
                delete[] st_VNK;
                exit(0);
            default:
                cout << "\n\nEnter correct choice!\n";
        }
    }

    delete[] st_VNK;
    return 0;
}

## output
Enter the number of student records you want: 3
-----------------ALL RECORDS-----------------

Name: Abir || Roll No: 1 || Class: SY || Branch: Computer Engineering || City: Pune

Name: Priya || Roll No: 2 || Class: TY || Branch: Computer Engineering || City: Nashik

Name: Rohan || Roll No: 3 || Class: B.TECH || Branch: Computer Engineering || City: Mumbai


----------FIND BY----------

 1)Roll No
 2)Name
 3)Print all records
 4)Exit

Enter your choice: 1

Enter the roll number you want to search: 2
Name: Priya || Roll No: 2 || Class: TY || Branch: Computer Engineering || City: Nashik


----------FIND BY----------

 1)Roll No
 2)Name
 3)Print all records
 4)Exit

Enter your choice: 2
Enter the name you want to search (case sensitive!!): Rohan
Name: Rohan || Roll No: 3 || Class: B.TECH || Branch: Computer Engineering || City: Mumbai


----------FIND BY----------

 1)Roll No
 2)Name
 3)Print all records
 4)Exit

Enter your choice: 3
Name: Abir || Roll No: 1 || Class: SY || Branch: Computer Engineering || City: Pune

Name: Priya || Roll No: 2 || Class: TY || Branch: Computer Engineering || City: Nashik

Name: Rohan || Roll No: 3 || Class: B.TECH || Branch: Computer Engineering || City: Mumbai


----------FIND BY----------

 1)Roll No
 2)Name
 3)Print all records
 4)Exit

Enter your choice: 4

