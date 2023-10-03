# Motivation
When employing mocks to substitute actual databases in unit tests, a common challenge arises wherein the tests may not accurately reflect the data in the database, thereby overlooking specific and unique scenarios.

To address this issue, Mockito strives to standardize the data being mocked.

# Structure
Imagine that are 2 SQL tables, with the following structures:

table1
> Column |Type
>--------|------------
> id| integer
> name| text
> menus| text

table2
> Column |Type
>--------|------------
> id| integer
> name| text
> description| text

Based on them, it is necessary to create a dictionary, where the keys are the names of the tables, and the values are a list of dictionaries, where these dictionary keys would be the table columns and the values are examples of data to be returned by Mockito.

In the example below, the dictionary will contain `table1` and `table2`, where the `table1` will have 2 data examples and the `table2` only will have 1.

_**data_file.py**_

    DEFAULT_BASES = {
        "table1": [
            {"id": 1, "name": "Guest", "menus": "menu_1"},
            {"id": 2, "name": "Some One", "menus": "menu_2"},
        ],
        "table2": [
            {"id": 1, "name": "OtherName", "Description": "Super important data"},
        ]
    }

# Method one()
## Basic utilization:
The function below returns the `id` and `name` from `table1`:

_**file.py**_

    def return_table_data(id):
        table_data = Table1.query.filter(
            Table1.id == id
        ).with_entities(
            Table1.id,
            Table1.name
        ).first()
        
        return table_data

The function test, using the method `one()` from `Mockito` will be something like this:

    from mockito.mockito import Mockito

    from data_file import DEFAULT_BASES
    from file import return_table_data
    
    
    @mock_patch('file1.Table1')
    class TestReturnData():
    def test_retorn_data(self, mock_table1):
        mock_table1.query.filter.return_value.with_entities.return_value.first.return_value = (
            Mockito(
                data_dict={"table1": ["id", "name"]},
                data_bases=DEFAULT_BASES,
            ).one()
        )
        
        response = retorna_profile(id = 1)
        print(response)
        print(response.id)
        print(response.name)
        print(response.to_dict())

Outputs:

    <MoMock>
    1
    Guest
    {"id": 1, "name": "Guest"}

The object return from the `Mockito` is called `MoMock`, which is a `Mock` with a method called `to_dict()`

## Column with alias:
To assign the alias `potato` to the `name` column within the function, provide the list `["name", "potato"]` to Mockito. Note that the `id` column will also be included in the result, but it won't be given an alias:

    from mockito.mockito import Mockito

    from data_file import DEFAULT_BASES
    from file import return_table_data
    
    
    @mock_patch('file1.Table1')
    class TestReturnData():
    def test_retorn_data(self, mock_table1):
        mock_table1.query.filter.return_value.with_entities.return_value.first.return_value = (
            Mockito(
                data_dict={"table1": ["id", ["name", "potato"]]},
                data_bases=DEFAULT_BASES,
            ).one()
        )
        
        response = retorna_profile(id = 1)
        print(response)
        print(response.id)
        print(response.potato)
        print(response.to_dict())

Outputs:

    <MoMock>
    1
    Guest
    {"id": 1, "potato": "Guest"}

## Non-existent column:
If a column is passed to `Mockito` that does not exist in `DEFAULT_BASES` for the table in question, it will have the value `invalid column` in its place, in the example below the `foo` column was chosen and it is not present in the `DEFAULT_BASES` dictionary for the `table1` table:

    from mockito.mockito import Mockito

    from data_file import DEFAULT_BASES
    from file import return_table_data
    
    
    @mock_patch('file1.Table1')
    class TestReturnData():
    def test_retorn_data(self, mock_table1):
        mock_table1.query.filter.return_value.with_entities.return_value.first.return_value = (
            Mockito(
                data_dict={"table1": ["id", "foo"]},
                data_bases=DEFAULT_BASES,
            ).one()
        )
        
        response = retorna_profile(id = 1)
        print(response)
        print(response.id)
        print(response.foo)
        print(response.to_dict())

Outputs:

    <MoMock>
    1
    invalid column
    {"id": 1, "foo": "invalid column"}

##Joins
