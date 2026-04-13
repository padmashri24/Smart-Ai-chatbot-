# Smart-Ai-chatbot-
import difflib
import time
from datetime import datetime

# =========================
# CHATBOT KNOWLEDGE
# =========================
questions = [
    "hello",
    "how are you",
    "what is python"
]

answers = [
    "Hi there! 👋",
    "I'm doing great! 😊",
    "Python is a programming language 🐍"
]

# =========================
# TASK STORAGE
# =========================
tasks = []

# =========================
# CHATBOT FUNCTION
# =========================
def get_chat_response(user):
    match = difflib.get_close_matches(user, questions, n=1, cutoff=0.5)
    
    if match:
        index = questions.index(match[0])
        return answers[index]
    else:
        return "I don't understand 😅"

# =========================
# ADD TASK
# =========================
def add_task():
    task = input("Enter task: ")
    tasks.append(task)
    print("✅ Task added!")

# =========================
# SHOW TASKS
# =========================
def show_tasks():
    if not tasks:
        print("No tasks yet!")
    else:
        print("\n📋 Your Tasks:")
        for i, t in enumerate(tasks, 1):
            print(f"{i}. {t}")

# =========================
# SET REMINDER
# =========================
def set_reminder():
    reminder_time = input("Set time (HH:MM:SS): ")
    print("⏰ Reminder set!")

    while True:
        current = datetime.now().strftime("%H:%M:%S")
        if current == reminder_time:
            print("🔔 Reminder! Time's up!")
            break
        time.sleep(1)

# =========================
# MAIN PROGRAM
# =========================
def main():
    print("🤖 Smart Assistant Started!")
    print("Type: chat / add / show / remind / exit\n")
    
    while True:
        command = input("You: ").lower()
        
        if command == "exit":
            print("Goodbye 👋")
            break
        
        elif command == "chat":
            msg = input("Say something: ")
            print("🤖", get_chat_response(msg))
        
        elif command == "add":
            add_task()
        
        elif command == "show":
            show_tasks()
        
        elif command == "remind":
            set_reminder()
        
        else:
            print("Unknown command!")

# Run program
main()
