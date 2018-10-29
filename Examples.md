## Example 1: Character Creation Date by Name

In this example we will look up a character by name and return the date the character was created. We do not want anything else in our returned data, just the name and the date of creation.

A small caveat to make it a little bit more interesting: We will look up the character using the lowercase version of the name as this is faster than having the server run a case-insensitive search. However, our response should contain the proper capitalization of our character's name.

Here is a short snippet that will retrieve this information, an explanation follows below.

```py
import auraxium.census as c
my_request = c.Request('character',
                       terms=[['name.first_lower', 'higby']],
                       show=['name.first', 'times.creation_date'])
print(my_request.retrieve())
```

This returns the following response (formatted as JSON):

```json
{
  "character_list": [{
    "name": {
      "first": "Higby"
    },
    "times": {
      "creation_date": "2012-11-20 16:02:37.0"
    }
  }],
  "returned": 1
}
```

As you can see, we were able to retrieve the information with just two commands, one for creating the request and one for retrieving the response.

-   `character` is the collection we want to access.
-   `terms` is a list of lists containing the fields we want to match. We only specified two values, so the match type 'equals' has been inferred.
-   `show` contains a list of all fields we want in our response.

_Note: `name.first_lower` and `times.creation_date` are still single keys, the dot is used to designate the position of the value in the data model (you can see the rest of the nested structure in our response data)._
