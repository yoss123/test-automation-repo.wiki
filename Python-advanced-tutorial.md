# Python Debugging With Pdb

On the head of the file put 'import pdb' and in the code add 'pdb.set_trace()' as your breakpoint in the code.

You can also add in one line 'import pdb; pdb.set_trace()' where you want the breakpoint.

When running the test add the option --pdb. for example: pytest test_case.py --pdb

When the code stops where you put the breakpoint use the next commands to debug your code:
- n ; Continue execution until the next line in the current function is reached
- c ; run to the end without stopping

***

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
To learn about fixture [click here](https://docs.pytest.org/en/6.2.x/fixture.html)

Example 1 (Fixture by request):
```Python
# contents of test_append.py
import pytest


# Arrange
@pytest.fixture
def first_entry():
    return "a"


# Arrange
@pytest.fixture
def second_entry():
    return 2


# Arrange
@pytest.fixture
def order(first_entry, second_entry):
    return [first_entry, second_entry]


# Arrange
@pytest.fixture
def expected_list():
    return ["a", 2, 3.0]


def test_string(order, expected_list):
    # Act
    order.append(3.0)

    # Assert
    assert order == expected_list
```

Example 2 (Fixture without the need to request them -> autouse=True):
```Python
# contents of test_append.py
import pytest


@pytest.fixture
def first_entry():
    return "a"


@pytest.fixture
def order(first_entry):
    return []


@pytest.fixture(autouse=True)
def append_first(order, first_entry):
    return order.append(first_entry)


def test_string_only(order, first_entry):
    assert order == [first_entry]


def test_string_and_int(order, first_entry):
    order.append(2)
    assert order == [first_entry, 2]
```

Example 3 (scope="module" ; only invoked once per test module (the default is to invoke once per test function)):
```Python
# content of conftest.py
import pytest
import smtplib


@pytest.fixture(scope="module")
# Possible values for scope are: function, class, module, package or session.
def smtp_connection():
    return smtplib.SMTP("smtp.gmail.com", 587, timeout=5)
```

```Python
# content of test_module.py


def test_ehlo(smtp_connection):
    response, msg = smtp_connection.ehlo()
    assert response == 250
    assert b"smtp.gmail.com" in msg
    assert 0  # for demo purposes


def test_noop(smtp_connection):
    response, msg = smtp_connection.noop()
    assert response == 250
    assert 0  # for demo purposes
```

**Fixture scopes**

Fixtures are created when first requested by a test, and are destroyed based on their scope:

**function**: the default scope, the fixture is destroyed at the end of the test.

**class**: the fixture is destroyed during teardown of the last test in the class.

**module**: the fixture is destroyed during teardown of the last test in the module.

**package**: the fixture is destroyed during teardown of the last test in the package.

**session**: the fixture is destroyed at the end of the test session.


Example 4 - yield fixtures (1. return is swapped out for yield ; 2. Any teardown code for that fixture is placed after the yield)
```Python
from uuid import uuid4
from urllib.parse import urljoin

from selenium.webdriver import Chrome
import pytest

from src.utils.pages import LoginPage, LandingPage
from src.utils import AdminApiClient
from src.utils.data_types import User


@pytest.fixture
def admin_client(base_url, admin_credentials):
    return AdminApiClient(base_url, **admin_credentials)


@pytest.fixture
def user(admin_client):
    _user = User(name="Susan", username=f"testuser-{uuid4()}", password="P4$$word")
    admin_client.create_user(_user)
    yield _user
    admin_client.delete_user(_user)


@pytest.fixture
def driver():
    _driver = Chrome()
    yield _driver
    _driver.quit()


@pytest.fixture
def login(driver, base_url, user):
    driver.get(urljoin(base_url, "/login"))
    page = LoginPage(driver)
    page.login(user)


@pytest.fixture
def landing_page(driver, login):
    return LandingPage(driver)


def test_name_on_landing_page_after_login(landing_page, user):
    assert landing_page.header == f"Welcome, {user.name}!"
```

Example 5 - Higher-scoped fixtures are executed first
```Python
import pytest


@pytest.fixture(scope="session")
def order():
    return []


@pytest.fixture
def func(order):
    order.append("function")


@pytest.fixture(scope="class")
def cls(order):
    order.append("class")


@pytest.fixture(scope="module")
def mod(order):
    order.append("module")


@pytest.fixture(scope="package")
def pack(order):
    order.append("package")


@pytest.fixture(scope="session")
def sess(order):
    order.append("session")


class TestClass:
    def test_order(self, func, cls, mod, pack, sess, order):
        assert order == ["session", "package", "module", "class", "function"]
```

Example 6 - Parametrizing fixtures (will be called multiple times, each time with the different parameter)
```Python
# content of conftest.py
import pytest
import smtplib


@pytest.fixture(scope="module", params=["smtp.gmail.com", "mail.python.org"])
def smtp_connection(request):
    smtp_connection = smtplib.SMTP(request.param, 587, timeout=5)
    yield smtp_connection
    print("finalizing {}".format(smtp_connection))
    smtp_connection.close()
```

Example 7 - Use fixtures in classes and modules with usefixtures
```Python
# content of conftest.py

import os
import shutil
import tempfile

import pytest


@pytest.fixture
def cleandir():
    old_cwd = os.getcwd()
    newpath = tempfile.mkdtemp()
    os.chdir(newpath)
    yield
    os.chdir(old_cwd)
    shutil.rmtree(newpath)
```
```Python
# content of test_setenv.py
import os
import pytest


@pytest.mark.usefixtures("cleandir")
class TestDirectoryInit:
    def test_cwd_starts_empty(self):
        assert os.listdir(os.getcwd()) == []
        with open("myfile", "w") as f:
            f.write("hello")

    def test_cwd_again_starts_empty(self):
        assert os.listdir(os.getcwd()) == []
```

Example 8 - using test parameters
```python
import pytest

class TestCompare:
    
    @pytest.mark.parametrize(
        "a,b,c,d",
        [
            pytest.param("1","2","3","4",id="params_set_number_1"),
            pytest.param("5","6","7","8",id="params_set_number_2")
        ]
    )
    def test_compare_job(self,a,b,c,d):
        print("a=" + a)
        print("b=" + b)
        print("c=" + c)
        print("d=" + d)
```

***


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
