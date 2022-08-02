# SQLite (sqlite3)
SQLite is a C library that provides a lightweight disk-based database that doesn’t require a separate server process and allows accessing the database using a nonstandard variant of the SQL query language. Some applications can use SQLite for internal data storage. It’s also possible to prototype an application using SQLite and then port the code to a larger database such as PostgreSQL or Oracle.

A complete tutorial can be found [here](https://docs.python.org/3/library/sqlite3.html)

***

# Pandas DataFrames
A Pandas DataFrame is a 2 dimensional data structure, like a 2 dimensional array, or a table with rows and columns.

Simple examples can be found [here](https://www.w3schools.com/python/pandas/pandas_dataframes.asp)
``` Python
import pytest
import sqlite3
import pandas as pd

def test_values_in_sqlite(self):
   db_name = '/Users/yossidahan/src/csv_editor/csv-paginator-py/tests/Test.db'
   connection = sqlite3.connect(db_name)
   df = pd.read_sql('select * from columns_status', con=connection)
   assert df.iloc[0]['columnName'] == 'b'

```

***

# Pytest - fixture
To learn about fixtures [click here](https://docs.pytest.org/en/6.2.x/fixture.html)

# Pytest - examples

Decorators
```Python
@pytest.mark.skip(reason="skip this test as it currently fails because of an open bug")
@pytest.mark.xfail(reason="open bug")
```

Exception validation
```Python
    def test_with_exception_validation(self):

        with pytest.raises(Exception) as e_info:
            x = 1/0
        assert e_info.typename + ": " + str(e_info.value) == 'ZeroDivisionError: integer division or modulo by zero'
```
