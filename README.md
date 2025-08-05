# Dictionaries-task
# Create dictionaries for 3 students
student1 = {'name': 'John', 'age': 19, 'marks': 90, 'sub': 'Python'}
student2 = {'name': 'Alice', 'age': 20, 'marks': 85, 'sub': 'Math'}
student3 = {'name': 'Bob', 'age': 18, 'marks': 95, 'sub': 'Java'}

# Store them in a list
students = [student1, student2, student3]

# Print name and age of each student
for student in students:
    print("name ->", student['name'])
    print("Age ->", student['age'])
    print()  # blank line for separation
