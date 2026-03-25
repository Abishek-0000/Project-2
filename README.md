# Project-2
# Student Grade Calculator

def calculate_grade(avg):
    if avg >= 90:
        return "A+"
    elif avg >= 75:
        return "A"
    elif avg >= 60:
        return "B"
    elif avg >= 50:
        return "C"
    else:
        return "Fail"

# Input marks
marks = []
for i in range(5):
    m = int(input(f"Enter mark {i+1}: "))
    marks.append(m)

total = sum(marks)
average = total / len(marks)

# Output
print("\nTotal Marks:", total)
print("Average:", average)
print("Grade:", calculate_grade(average))
