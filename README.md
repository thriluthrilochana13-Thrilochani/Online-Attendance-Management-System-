# Online-Attendance-Management-System

attendance = {}

while True:
    print("\n--- Attendance Management System ---")
    print("1. Add Student")
    print("2. Mark Attendance")
    print("3. View Attendance")
    print("4. Attendance Summary")
    print("5. Exit")

    choice = input("Enter your choice: ")

    if choice == "1":
        name = input("Enter student name: ")
        attendance[name] = "Not Marked"
        print("Student added successfully!")

    elif choice == "2":
        name = input("Enter student name: ")

        if name in attendance:
            status = input("Enter P for Present or A for Absent: ")

            if status.upper() == "P":
                attendance[name] = "Present"
                print("Attendance marked as Present")
            elif status.upper() == "A":
                attendance[name] = "Absent"
                print("Attendance marked as Absent")
            else:
                print("Invalid attendance status!")
        else:
            print("Student not found!")

    elif choice == "3":
        print("\nStudent Attendance Details:")
        for name, status in attendance.items():
            print(name, ":", status)

    elif choice == "4":
        present = list(attendance.values()).count("Present")
        absent = list(attendance.values()).count("Absent")

        print("Total Students:", len(attendance))
        print("Present Students:", present)
        print("Absent Students:", absent)

    elif choice == "5":
        print("Thank you!")
        break

    else:
        print("Invalid choice! Try again.")

