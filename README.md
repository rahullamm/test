import json
import os


FILENAME = "dashboard.json"


def load_data():
    if os.path.exists(FILENAME):
        with open(FILENAME, "r") as file:
            return json.load(file)
    return [] 


def save_data(data_list):
    with open(FILENAME, "w") as file:
        json.dump(data_list, file, indent=4) 

        
def add_task(tasks_list):
    new_task = input("Enter your new task: ")
    tasks_list.append(new_task)
    save_data(tasks_list) 
    print(f"Task '{new_task}' locked in and saved to disk.")


my_tasks = load_data() 

while True:
    print(f"\n--- Current Tasks ({len(my_tasks)}) ---")
    for i, t in enumerate(my_tasks, 1):
        print(f"{i}. {t}")
        
    choice = input("\nAdd task? (y/n): ").lower()
    if choice == 'y':
        add_task(my_tasks)
    else:
        print("Peace out, gng!")
        break
    
