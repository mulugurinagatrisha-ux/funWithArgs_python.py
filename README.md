# funWithArgs_python.py
1. student management and result processing system ?
# create separate functions for student details.
# display student information.
def display_student(student_id, name):
    print(f'Student Details')
    print(f'Student ID: {student_id}') 
    print(f'Student Name: {name}')
display_student(101,'Rahul')
print()
# calculate and display total marks.
def marks(mark1,mark2,mark3,mark4,mark5):
    totalmarks=mark1+mark2+mark3+mark4+mark5
    print(f'Total Marks: {totalmarks}')
marks(90,85,95,78,88)
print() 
# calculate and display percentage.
def percen(totalmarks):
    percentage=(totalmarks/500)*100
    print(f'percentage: {percentage}%')
percen(436)
print()
# find grade percentage.
def grade(percentage):
    if percentage>=90:
        print('Grade: A')  
    elif percentage>=75:
        print('Grade: B')
    elif percentage>=60:
        print('Grade: C')
    elif percentage>=40:
        print('Grade: D')
    else:
        print('Fail') 
grade(87.2)
print()  
# Display highest subject mark.
def highest(mark1,mark2,mark3,mark4,mark5):
    highest=max(mark1,mark2,mark3,mark4,mark5)
    print(f'Highest Mark Subject: {highest}')
highest(90,85,95,78,88)
print()
# Display lowest subject mark.
def lowest(mark1,mark2,mark3,mark4,mark5):
    lowest=min(mark1,mark2,mark3,mark4,mark5)
    print(f'lowest Mark Subject: {lowest}')
lowest(90,85,95,78,88)
print()
# check pass/fail.
def pass_fail(mark1,mark2,mark3,mark4,mark5):
    if mark1<35 or mark2<35 or mark3<35 or mark4<35 or mark5<35:
        print('fail')
    else:
        print(f'Result: pass')
pass_fail(90,85,95,78,88)   


Output :

Student Details
Student ID: 101
Student Name: Rahul

Total Marks: 436

percentage: 87.2%

Grade: B

Highest Mark Subject: 95

lowest Mark Subject: 78

Result: pass
    
