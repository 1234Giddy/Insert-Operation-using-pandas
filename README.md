# Insert-Operation-using-pandas
This project demonstrates how to perform insert operations in a dataset using the Pandas library in Python. It focuses on inserting new rows and columns into a DataFrame efficiently — one of the most common data manipulation tasks in data analysis and data engineering workflows. 
import pandas as pd

# Create a sample DataFrame
data = {
    'Name': ['Alice', 'Bob', 'Charlie'],
    'Age': [25, 30, 35]
}
df = pd.DataFrame(data)

# Insert a new column at position 1
df.insert(1, 'City', ['New York', 'London', 'Sydney'])

# Insert a new row using loc
new_row = {'Name': 'Diana', 'Age': 28, 'City': 'Toronto'}
df.loc[len(df)] = new_row

print("Updated DataFrame:")
print(df)
Insert at the end
#python program for inserting
#an element in an unsorted array
#method to insert element
def insert(arr,element):
arr.append(element)
#Driver's code
If__name__='__main__':
#declaring array anmd key to insert
arr = [12,16,20,40,50,70]
key = 26
#array before inserting element
insert (arr, key)
print("After Inserting:")
print(arr)
#output
Before Inserting:
[12,16,20,40,50,70]
After Inserting:
[12,16,20,40,50,70,26]


*
