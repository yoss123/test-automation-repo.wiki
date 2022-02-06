[**Full excellent tutorial**](https://www.youtube.com/watch?v=fH4AWp9hzZM&list=PLL34mf651faPOf5PE5YjYgTRITzVzzvMz&index=1)

**1. Python download** ([Selenium Python Tutorial #2 - How to Install Python on Windows OS](https://www.youtube.com/watch?v=Ryeg5W7OFEk&list=PLL34mf651faPOf5PE5YjYgTRITzVzzvMz&index=2))<br>
Google "Python download", click on the button under the text "Download the latest version for Windows" and follow the custom installation steps from 3:40 in the video

**2. PyCharm download & Install** ([Selenium Python Tutorial #4 - How to Install Pycharm on Windows](https://www.youtube.com/watch?v=RzZdf0LSqE4&list=PLL34mf651faPOf5PE5YjYgTRITzVzzvMz&index=4))<br>
Google "PyCharm", click the 1st result from Jetbrains, click on "Download" -> Windows -> Community, execute the downloaded exe file and continue the steps in the video from 4:00.<br>
Make sure you're using the latest version of Python you installed in the previous step (File->Settings->Project->Python Interpreter). If not, change it by locating the Python.exe in the installed Python directory).<br>

**3. Installing Selenium in Python** ([Selenium Python Tutorial #5 - How to Install Selenium in Python](https://www.youtube.com/watch?v=mvJ1dNHH3vM&list=PLL34mf651faPOf5PE5YjYgTRITzVzzvMz&index=5))<br>
To see if selenium is installed on your machine, open Command Prompt and execute the command "pip list".<br>
To install Selenium on your machine run the command "pip install selenium" in Command Prompt.<br>
Basically, pip is the aquivalent of the POM.xml in Maven projects in Java (it downloads the all the relevant packages for selenium).<br>

**4. Installing Selenium in PyCharm** ([Selenium Python Tutorial #6 - How to Install Selenium in Pycharm](https://www.youtube.com/watch?v=7KgpfT6vgUs&list=PLL34mf651faPOf5PE5YjYgTRITzVzzvMz&index=6))<br>
Nothing to do here ! Just make sure Selenium is installed in your PyCharm: Click on the project -> File->Settings->Project->Python Interpreter, and see that selenium is in the packages list. If not then follow the steps starting 3:40 in the video.<br>

**5. Installing KITE (AI Code AutoComplete) plugin in PyCharm** ([Selenium Python Tutorial #7 - How to Install Kite in Pycharm](https://www.youtube.com/watch?v=5vftg-eqK8M&list=PLL34mf651faPOf5PE5YjYgTRITzVzzvMz&index=7))<br>
No need to view the video. Just click on File->Settings->Plugins->Marketplace-> search for KITE and click on INSTALL.<br>

**6. Running Selenium test with Chrome** ([Selenium Python Tutorial #8 - How to Run Selenium Test in Chrome](https://www.youtube.com/watch?v=z-biUumQxlw&list=PLL34mf651faPOf5PE5YjYgTRITzVzzvMz&index=8))<br>
[Download webdriver from Selenium website link](https://www.selenium.dev/documentation/webdriver/getting_started/install_drivers/), extract and save it locally.<br>

**7. Using WebDriver manager in Python** ([Selenium Python Tutorial #11 - How to use Webdriver Manager for Python](https://www.youtube.com/watch?v=Z3M2GBu8t_k&list=PLL34mf651faPOf5PE5YjYgTRITzVzzvMz&index=12))<br>
Simply download WedDriver manager package from PyPI using pip command and start using it in your code.<br>

***

### Python vs Java<br>
**Comments:** # for a line in Python vs // in Java. Also, triple quotes (""" aaa """) can be used for multiline comments vs "/** **/" in Java<br>
**Variable type:** No need to declare variable type in Python<br>
**File naming conventions:** file_name_in_python.py - FileNameInJava.java<br>
**String assignment:** In Python you can use double quote or single quote ('), for example: x="aaa" or y='bbb'<br>
**How to know the type/class-name of a variable:** print(type(x)) while x is a variable of any type/class

***

### Useful functions<br>
**bool(x)** : x=0 function return false ; x=10 function return true ; x="" function return false ; x="aaa" function return true

***

### String functions<br>
To see the full list of the String functions google "python documentation" => Library reference => Common string operations.<br>
You can also view the full list of string functions [here](https://docs.python.org/3/library/stdtypes.html#text-sequence-type-str)<br><br>
**len(s)** - Return the length of the string<br>
**str(s)** - Converts s variable to a string<br>
**str.upper()** - converts a string to uppercase<br>
**str.count(sub[, start[, end]])** - how many instances of a substring is within a string between 'start' & 'end' positions (optional).<br>
For example, if x="abcdefgabcdefgabcdefg" then x.count("a", 5,15) will return 2<br>
**str.isupper()** - return true if all the characters in the string are upper case<br>
**str.islower()** - return true if all the characters in the string are lower case<br>
**str.split(sep=None, maxsplit=- 1)** - Return a list of the words in the string, using sep as the delimiter string<br>
**str.rsplit(sep=None, maxsplit=- 1)** - behaves like split() but from the right
**str.strip()** - If no parameter used then trim the string from blank space at the beginning & the end of the string.<br>
If special characters sent as parameters then remove them from the string. For example, str.strip('!$7;') then removes the characters !,$,7,; from the string.<br>
**str.lstrip([chars])** - removes any leading characters<br>
**str.rstrip([chars])** - removes any trailingcharacters<br>
**replace(old, new[, count])** - Return a copy of the string with all occurrences of substring old replaced by new<br>
**str.find(sub[, start[, end]])** - Return the lowest index in the string where substring sub is found within the slice s[start:end].<br>
Optional arguments start and end are interpreted as in slice notation. Return -1 if sub is not found.<br>
**str.index(sub[, start[, end]])** - Like find(), but raise ValueError when the substring is not found.<br>

***

### String slicing<br>
str[startindex:endindex:step]<br>
Example 1: If str="this is an example" then print(str[1:6:2]) will print: hsi<br>
Example 2: If str="this is an example" then print(str[::-1]) will print the string in reverse: elpmaxe na si siht<br>

***

### String formating<br>
x="Yossi"<br>
y="Avi"<br>
Example 1: print("My name is "+x+" and his name is "+y)<br>
Example 2: print("My name is {0} and his name is {1}".format(x,y))<br>
Both examples above will print the same text<br>

***

### Lists<br>
In Python, we can define a list of items from different types, for example:<br>
my_list = [1,"12",40.5,1,"str"]<br>
print(my_list[2]) => 40.5<br>
print(type(my_list) => <class 'list'><br>
print(my_list[1:3]) => ['12', 40.5]<br>
print(my_list[1:4:2]) => ['12', 1]<br>

***

### List methods<br>
**list.append** - Add an item to the end of the list.<br>
**list.insert** - Insert an item at a given position.<br>
**list.remove**- Remove the first item from the list whose value is equal to x.<br>
**list.pop** - Remove the item at the given position in the list, and return it.<br>
**list.index** - Return zero-based index in the list of the first item whose value is equal to x.<br>
**list.count** - Return the number of times x appears in the list.<br>
**list.sort** - Sort the items of the list in place.<br>
**list.reverse** - Reverse the elements of the list in place.<br>
**list.copy** - Return a shallow copy of the list.<br>
**list.clear** - Remove all items from the list.<br>

***

### Sets<br>
Set differ from List in 2 things: 1. It doesn't holds duplicate values and 2. the elements in it are not ordered.<br>
Also, in declaration we use {} instead of [], for example:<br>
set_sample = {10,"20",40.5}
We can also declare a Set in the next way:<br>
set_sample_2 = set((45,"46",47,"48"))<br>
Set will delete duplicated values of the set if declared, for example:<br>
set_sample_3 = {10,10,20,30,20,30} ; print(set_sample_3) => {20,10,30} ; print(len(set_sample_3)) => 3 ; print(20 in set_sample_3) => true

***

### Set methods<br>
For full list of Set methods see the [documentation on Set](https://docs.python.org/3/library/stdtypes.html#set-types-set-frozenset)<br>
**set_sample.issubset(other)** - Test whether every element in the set_sample is in other<br>
**set_sample.issuperset(other)** - Test whether every element in other is in the set.<br>
**set_sample.union(others)** - Return a new set with elements from the set and all others<br>
**set_sample.intersection(others)** - Return a new set with elements common to the set and all others<br>
**set_sample.difference(others)** - Return a new set with elements in the set that are not in the others<br>
**set_sample.symmetric_difference(other)** - Return a new set with elements in either the set or other but not both<br>
**set_sample.update(others)** - Update the set, adding elements from all others<br>
**set_sample.intersection_update(others)** - Update the set, removing elements found in others<br>
**add(elem)** - Add element elem to the set.<br>
**remove(elem)** - Remove element elem from the set. Raises KeyError if elem is not contained in the set.<br>
**discard(elem)** - Remove element elem from the set if it is present.<br>
**pop()** - Remove and return an arbitrary element from the set. Raises KeyError if the set is empty.<br>
**clear()** - Remove all elements from the set.<br>

***

### Tuples<br>
Tuple are indexed, allow duplicate values and cannot be modified (immutable) - kind of immutable List. For example:<br>
```python
demo_tuple=(1,"2",True,3.5,44,"55",6,False)<br>
```

***

### Dictionaries<br>
A mapping object maps hashable values to arbitrary objects. Mappings are mutable objects. There is currently only one standard mapping type, the dictionary.<br>
**Examples** to defined dictionaries:<br>
```python
demo_dict = {}
demo_dict1 = {3:12, 1:45, 2:55}
demo_dict2 = {"a":"aaa", "c":bbb", "b":"ccc"}
demo_dict3 = {'x':"dd", 2:15, 6:"rtrt", "sdk":3}
```
**Examples** on how to add/change key-value pair to a dictionary:
```python
demo_dict2['jkf']='holly'
demo_dict1[1]=60
```
**Example** on hoe to remove value from a dictionary:<br>
```python
demo_dict2.pop("c")
```
To review the **Dictionary methods** in the Python documentation click [here](https://docs.python.org/3/library/stdtypes.html#mapping-types-dict) ; To review the common used Dictionary methods watch [this video](https://www.youtube.com/watch?v=I-X1Y7TItpM&list=PLL34mf651faPOf5PE5YjYgTRITzVzzvMz&index=30)<br>

***

### If-Else statements<br>
For example, **executing the next code:**<br>

```python
if(False):
    print("1st true")
    print("2nd true")
elif(False):
    print("1st canonical false")
    print("2nd canonical false")
else:
    print("1st false")
    print("2nd false")
```

**Will result the next output:**<br>
1st false<br>
2nd false<br>

***

### While loop<br>
**The next example:**<br>

```python
counter=0
city="Tel-Aviv"
while counter < len(city):
    print(city[counter])
    counter+=1
print("end of while loop")
```

**Will result:**<br>
T<br>
e<br>
l<br>

***

### For loop<br>
**The next example:**<br>

```python
cities = [["India", "Delhi"],["Australia", "Melbourne"],["Israel", "TLV"]]
for country, city in cities:
    print(country, city)
```

**Will result:**<br>
India Delhi<br>
Australia Melbourne<br>
Israel TLV<br>

***

### Zip (build-in) function<br>
The Zip is a **build-in function in Python** that takes Iterator 1 and map it to iterator 2.<br><br>
**For example:**<br>

```python
list_of_countries = ["India","USA","Australia","Israel"]
list_of_cities = ["Pune","NY","Melbourne","TLV"]
s = zip(list_of_countries,list_of_cities)
print(list(s))
```

**Will result:**<br>
[('India', 'Pune'), ('USA', 'NY'), ('Australia', 'Melbourne'), ('Israel', 'TLV')]<br><br>
**To read more about build-in functions in Python [click here](https://docs.python.org/3/library/functions.html)**

***

### Range (build-in) function<br>
range(start, stop[, step])<br><br>
**For example:**<br>

```python
for x in range(1,10,2):
    print(x)
```

**Will result:**<br>
1<br>
3<br>
5<br>
7<br>
9<br><br>
**To read more about build-in functions in Python [click here](https://docs.python.org/3/library/functions.html)**<br>

***

### Functions<br>
**The next example:**<br>

```python
def addition(x,y):
    """
    This is an example for a function documentation
    :param x:
    :param y:
    :return: The sum of the 2 int parameters passed to this function
    """
    return x+y

print("The return value from addition(x,y) is: ",addition(5,4))
```

**Will result:**<br>
The return value from addition(x,y) is:  9

***

### Function arguments<br>
**The next example:**<br>

```python
def sub_demo(x=8,y=2):
    return x-y
print(sub_demo(10,5))
print(sub_demo(10))
print(sub_demo())
print(sub_demo(y=1,x=0))
```

**Will result:**<br>
5<br>
8<br>
6<br>
-1<br>

***

### Datetime module<br>
**The next example:**<br>

```python
import datetime
current_date = datetime.datetime.today().date()
current_time = datetime.datetime.today().time()
current_datetime = datetime.datetime.today()
current_datetime_formated = current_datetime.strftime('%Y-%m-%d-%H-%M-%S-%f')
```

**Will result:**<br>
2022-01-28<br>
17:45:32.883564<br>
2022-01-28 17:45:32.883564<br>
2022-01-28-17-45-32-883564<br><br>

**To learn more from the documentation about Datetime module [click here](https://docs.python.org/3/library/datetime.html)**<br>

***

### Classes and Objects<br>
**The next example:** ('self' is equivalent for 'this' in Java)<br>

```python
class Employee:

    not_self_email_example = "not_self_variable_example"

    def __init__(self, fname, lname, email):
        self.fname = fname
        self.lname = lname
        self.email = email

    def greet_person(self):
        print("Welcom to our company "+self.fname)

    def print_not_self_variable_example(self):
        print(Employee.not_self_email_example)

employee1 = Employee('Avi', 'Kalo', 'avi.kalo@gmail.com')

employee1.greet_person()
print(employee1.fname)
employee1.print_not_self_variable_example()
```

**Will result:**<br>
Welcom to our company Avi<br>
Avi<br>
not_self_variable_example<br><br>

[Click here to read more about "Access Modifiers in Python : Public, Private and Protected"](https://www.geeksforgeeks.org/access-modifiers-in-python-public-private-and-protected/)<br><br>

***

### Inheritence<br>
In Python there can be inheritance from multiple classes. For example:<br>
class A:<br>
...<br>
class B:<br>
...<br>
class C(A,B):<br>
...<br>
The order of the inheritance in class C is from left-to-right, namely, A and then B,<br>

***

### Modules<br>
Modules in Python are like packages in Java. To use elements defined in a .py file from other package (module) we need to import it using the next syntax:<br>
from [module name] import [.py file name]<br>
And then we can use the functions/classes/etc. from that file<br>

***

### Exception handling<br>
**The next example:**<br>
```python
try:
    print("Enter 1st number:")
    x = int(input())
    print("Enter 2nd value:")
    y = int(input())
    print(x/y)
except Exception as e:
    print(e)
    print("In except block")
else:
    print("In else block")
finally:
    print("This is always executed")
```

**Will result:**<br>
Enter 1st number:<br>
8<br>
Enter 2nd value:<br>
0<br>
division by zero<br>
In except block<br>
This is always executed<br><br>

***

### Writing to and reading from a file<br>
**The next example will write to a file the list of numbers:**<br>

```python
file_sample = open("writeExample.txt", "w")
list_of_ints = [0,1,3,5,9,10]
for item in list_of_ints:
    file_sample.write(str(item)+"\n")
file_sample.close()

file_sample = open("writeExample.txt", "a")
file_sample.write("Appending new line")
file_sample.close()

file_sample = open("writeExample.txt", "r")
print(file_sample.read())
print(file_sample.readline())
file_sample.close()

with open("writeExample.txt", "a") as appender_demo_1:
    appender_demo_1.write("Appending text to the file without the need to specify closing the file")

with open("writeExample.txt", "r") as appender_demo_2:
    print("Reading text from the file without the need to specify closing the file")
    print(appender_demo_2.read())
```

To learn more about writing to and reading from files [click here](https://docs.python.org/3/tutorial/index.html) (Python->Documentation->Tutorials->Reading and writing files)<br>

***

### Reading from and writing to Excel file<br>
1st we need to download a package that will help us to work with Excel files. So, google "python excel" and look for a package to download. For example, [this link](https://www.python-excel.org/) list some packages. One of the recommended packages is [openpyxl](https://pypi.org/project/openpyxl/). Install it by running the command "pip install openpyxl" in the command line.<br>

Example for writing to Excel file:<br>
```python
from openpyxl import Workbook

workbook_sample = Workbook()
worksheet_sample = workbook_sample.active

# test_data = [['1a','1b'],['2a','2b'],['3a','3b']]
# for data in test_data:
#     worksheet_sample.append(data)
# workbook_sample.save("test_data.xlsx")

for i in range(1,4):
    for j in range(1,10):
        worksheet_sample.cell(row=j,column=i).value = i+j
workbook_sample.save("workbook_demo.xlsx")
```

Example for reading from Excel file:<br>
```python
from openpyxl import Workbook, load_workbook

workbook_sample = load_workbook("test_data.xlsx")
worksheet_demo = workbook_sample["Sheet"]

print(worksheet_demo['A2'].value)
print(workbook_sample["Sheet"]["A2"].value)
print(worksheet_demo.cell(row=2,column=2).value)

print("\nIterating over ALL cells")
row_count = worksheet_demo.max_row
column_count = worksheet_demo.max_column
for i in range(1,row_count+1):
    for j in range(1,column_count+1):
        print(worksheet_demo.cell(row=i,column=j).value)
```

***

### Generating Test Data using Python Faker<br>
1st we need to download the Faker package. So, google "python faker" and look for a package to download. Open cmd and execute "pip install Faker".<br>
Example:<br>
```python
from faker import Faker
from openpyxl import Workbook

workbook_sample = Workbook()
worksheet_sample = workbook_sample.active

# fake_data = Faker()
fake_data = Faker("he_IL")
# fake_data = Faker['en_US','he_IL']

for i in range(1,10):
    for j in range(1,4):
        worksheet_sample.cell(row=i,column=1).value=fake_data.name()
        worksheet_sample.cell(row=i, column=2).value = fake_data.email()
        worksheet_sample.cell(row=i, column=3).value = fake_data.address()
workbook_sample.save("testData.xlsx")
```

***

### SelectorsHub<br>
Download SelectorsHub and install it on your browser.<br>
To use it: open devTools (F12) and on the right pane select the tab of SelectorsHub. Right click on the element in the page and select 'Inspect'. This will give you several options to locate the Web Element (xPath, CssSelector & more).

Next lesson - [Python for Testers #39 - Exception Handling in Python](https://www.youtube.com/watch?v=Sd8cE_mdu_0&list=PLL34mf651faPOf5PE5YjYgTRITzVzzvMz&index=50)




