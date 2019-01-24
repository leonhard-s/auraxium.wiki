# General information

## Endpoint

The base URL for all Census API requests is https://census.daybreakgames.com/. The base version will display an introductory page similar to this one.

Game data is accessed using the following URL structure: `https://census.daybreakgames.com/[<service_id>/]<verb>/<namespace>/<collection>/<query>`

The following sections will go over the individual parts of this URL structure, along with basic examples.

## Namespaces

A request's namespaces (aka. "game") tells the server which database the request wishes to access. The following namespaces are currently published:

| Namespace  | Game version                    |
| ---------- | :------------------------------ |
|   `dcuo`   | DC Universe Online (PC and PS3) |
|    `eq2`   | EverQuest II                    |
|    `ps2`   | PlanetSide 2 (PC)               |
| `ps2ps4us` | PlanetSide 2 (PS4) - US Server  |
| `ps2ps4eu` | PlanetSide 2 (PS4) - EU Server  |

**Note:** The depreciated legacy namespaces like `ps2:v1` seem to have been taken offline as of Jan 2019.

## Collections

A collection is a table in the server's database. They are generally namespace-specific, although the PlanetSide 2 namespaces `ps2`,  `ps2ps4eu` and `ps2ps4us` do seem to share the same object model.

### Listing available collections

When accessing a namespace without specifying a collection, the server will return information about the collections available for that namespace. Here is a list of them if you want to take a look - it is advisable to copy the contents of the JSON response into a code editor or online tool like [Secretmapper's JSON Viewer](http://jsonviewer.arianv.com/) for easier viewing.

| Namespace  | Count | Link                                          |
| ---------- | ----: | :-------------------------------------------- |
|   `dcuo`   |    30 | https://census.daybreakgames.com/get/dcuo/     |
|    `eq2`   |    33 | https://census.daybreakgames.com/get/ep2/      |
|    `ps2`   |   111 | https://census.daybreakgames.com/get/ps2/      |
| `ps2ps4us` |   111 | https://census.daybreakgames.com/get/ps2ps2eu/ |
| `ps2ps4eu` |   111 | https://census.daybreakgames.com/get/ps2ps2us/ |

These URLs return JSON documents containing lists of collections. As an example, here is the entry for the `outfit` collection for PlanetSide 2:

```json
{
  "name": "outfit",
  "hidden": false,
  "count": "?",
  "resolve_list": ["leader", "leader_name", "leaders_stat_history", "member", "rank", "member_character",
                   "member_character_name", "member_characters_stat_history", "member_online_status"]
}
```

The `name` field contains the name of the collection. The `hidden` flag appears to control whether the collection is accessible to the API. If specified, `count` shows the size of the collection, i.e. the number of entries for that table.

Some collections also have a non-empty `resolve_list`, whose purpose will be covered in the [Query Commands](#query-commands) section.

## Accessing a collection

When accessing a collection without any arguments, the server will return the first entry in a collection. To see other data, you could either just *return more results* using the `limit` [query command](#query-commands), but for collections with thousands of entries, this becomes unfeasible rather quickly, and also puts a lot of load on the API for no good reason.

In the interest of bandwidth, we need to filter the collection for the entries we are interested in by passing any number of field/value pairs to the collection. This is done by appending a `?` to your URL, which tells the server to interpret the rest of the string as an argument to the query.

As an example, the following URL returns the faction whose `faction_id` field has a value of `0`: https://census.daybreakgames.com/get/ps2/faction?faction_id=0

Some collection have nested keys, like the `item` collection's `name` field, which is localized for different languages. These inner keys can be accessed using the dot operator `.`. Here is an example for querying an item by its English locale name: https://census.daybreakgames.com/get/ps2/item?name.en=Force-Blade

You can chain any number of field/value pairs together using the `&` operator. The following query only looks for items that are both knives (`item_category_id=2`) and specific to the Terran Republic (`faction_id=3`): https://census.daybreakgames.com/get/ps2/item?item_category_id=2&faction_id=3

### Search modifiers

Sometimes you want to match by something other than an exact match. This can be done by prefixing your value with a search modifier. Here is a list of all available search modifiers:

| Character | Search Modifier        |
| --------- | ---------------------- |
| <         | Less than              |
| [         | Less than or equal     |
| >         | Greater than           |
| ]         | Greater than or equal  |
| ^         | Starts with (RegEx)    |
| *         | Contains (RegEx)       |
| !         | Not equal to           |

You may only use one search modifier per field/value pair, but you can re-use the same field to apply multiple requirements, which are then combined with a Boolean AND operator (i.e. all filter terms need to apply before an entry is matched).

### Listing available fields

To be able to filter a collection by its fields necessitates knowing the names of the fields available.

The only real way to do this is to just open up a browser tab and *try it out*. If you want to feel a little less like you're just using trial-and-error, you can append your query with `?c:includeNull=1`, which will cause fields that are not populated for the entry you're viewing to be displayed as well.

This example also shows the fields used by the heat mechanic despite the weapon not using a heat mechanic, hence the value "NULL" in the corresponding fields: https://census.daybreakgames.com/get/ps2/weapon?c:includeNull=1

The odd-looking `c:includeNull` is a query command, which will be covered in the next section.

## Query commands

Query commands are special instructions that are passed on to the server. They are used identically to the field/value pairs above, but are prefixed with `c:` to distinguish them from similarly-named fields.

It should be noted that query commands will fail without warning. It is on you to make sure it does what you want it to, as the API will just ignore them if they are erroneous.

### Common query commands

The following is a list of query commands that are especially common. 

| Query command   | Example                  | Description |
| --------------- | ------------------------ | ----------- |
| case            | `c:case=false`           | By default, all text searches are case-sensitive. Setting this flag to `False` will enable a case-insensitive search. |
| hide            | `c:hide=field1,field2`   | Hides the fields listed from the response. `show` will overrule this. |
| limit           | `c:limit=10`             | Allows returning more than one result. |
| show            | `c:show=field1,field2`   | Only include the fields listed in the response. This will overrule `hide`. |
| sort            | `c:sort=field,field:-1`  | Sorts the response entries by the fields given. Appending a field name with `:-1` will sort in descending order. |
| start           | `c:start=10`             | Skips the given number of results. When combined with `limit`, this can be useful for creating page views of large datasets. |

For a more comprehensive list of query commands, along with proper examples and detailed usage instructions, visit the [~~Query Commands Wiki page~~](#) (Under construction).

## Service IDs

Service IDs are used by the API endpoint to identify the services accessing it. The service ID is added to the URL before the verb, like this:

`https://census.daybreakgames.com/s:<service_id>/<verb>/<collection>`

If no service ID is specified, the default service ID, `s:example` will be used instead. This service ID is available to anyone and provides full access to the API, but it is limited to a few requests per minute. To bypass this limitation, you need to apply for your own, private service ID.

You can submit your application using [this form](https://census.daybreakgames.com/#devSignup). Tell them what you're doing and how to contact you. This process is free and appears to be automatic. A few hours after submission, you will receive an email with your private service ID.

### Important
Your service ID is **private**. It is used to identify your application, so be sure to keep it in a safe place - you don't want to accidentally push it onto your GitHub repository.