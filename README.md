from datetime import datetime, timedelta

def create_language_plan(start="08:00", end="22:00"):
    schedule = []

    fmt = "%H:%M"
    start_time = datetime.strptime(start, fmt)
    end_time = datetime.strptime(end, fmt)

    # Language learning activities
    activities = [
        ("Vocabulary Practice (flashcards/new words)", 30),
        ("Grammar Study (rules & exercises)", 30),
        ("Listening Practice (podcast, video, songs)", 30),
        ("Speaking Practice (repeat phrases, record yourself)", 30),
        ("Break", 15),
        ("Reading (articles, short stories)", 30),
        ("Writing Practice (journal, short text)", 30),
        ("Review (summarize what you learned today)", 20),
    ]

    current = start_time
    for activity, minutes in activities:
        end_block = current + timedelta(minutes=minutes)
        if end_block > end_time:
            break
        schedule.append(f"{current.strftime(fmt)} - {end_block.strftime(fmt)} | {activity}")
        current = end_block

    return schedule

def main():
    print("📚 Daily Language Learning Planner")
    wake = input("Enter study start time (HH:MM, default 08:00): ") or "08:00"
    finish = input("Enter finish time (HH:MM, default 22:00): ") or "22:00"

    plan = create_language_plan(wake, finish)
    print("\n=== Your Language Learning Plan ===")
    for line in plan:
        print(line)

if __name__ == "__main__":
    main()

