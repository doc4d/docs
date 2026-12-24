---
id: compute
title: $compute 
---

Calculate on specific attributes (*e.g.*, `Employee/salary/?$compute=sum)` or in the case of an Object attribute (*e.g.*, Employee/objectAtt.property1/?$compute=sum)


## Description   

This parameter allows you to do calculations on your data. 

If you want to perform a calculation on an attribute, you write the following:

 `GET  /rest/Employee/salary/?$compute=$all`

If you want to pass an Object attribute, you must pass one of its property. For example:

 `GET  /rest/Employee/objectAtt.property1/?$compute=$all`

You can use any of the following keywords:


|Keyword|	Description|
|---|---|
|$all|	A JSON object that defines all the functions for the attribute (average, count, min, max, and sum for attributes of type Number and count, min, and max for attributes of type String|
|average|	Get the average on a numerical attribute|
|count|	Get the total number in the collection or dataclass (in both cases you must specify an attribute)|
|min	|Get the minimum value on a numerical attribute or the lowest value in an attribute of type String|
|max|	Get the maximum value on a numerical attribute or the highest value in an attribute of type String|
|sum|	Get the sum on a numerical attribute|

### Calculating on related entities

<details><summary>History</summary>

|Release|Changes|
|---|---|
|21 R6|Added|

</details>

You can perform a calculation on an attribute of related entities. Pass a relation attribute of type `relatedEntities`, followed by a storage attribute of the related dataclass. For example, if *staff* is the relation attribute of the Company dataclass that returns its employees:

 `GET  /rest/Company/staff.salary/?$compute=sum`

To get the number of related entities, pass the relation attribute alone. Only the `count` and `$all` keywords are supported in this case:

 `GET  /rest/Company/staff/?$compute=count`

An [exposed alias attribute](../ORDA/ordaClasses.md#aliases-for-calculations-on-related-attributes) can replace the relation attribute or the whole path.

The [supported paths](../ORDA/entities.md#supported-paths) and the [recommended indexes](../ORDA/entities.md#using-indexes) are the same as for the ORDA functions such as [`.sum()`](../API/EntitySelectionClass.md#sum). Other paths to related attributes return an error. Note that:

- each related entity counts only once, even if the request is made on an entity set that contains the same entity several times,
- [restrict filters](../ORDA/entities.md#restricting-entity-selections) of the related dataclass are applied,
- the request is refused with an HTTP status 401 if the session does not have the `read` [permission](../ORDA/privileges.md) on the related dataclass or attribute.


## Example  

If you want to get all the computations for an attribute of type Number, you can write:

 `GET  /rest/Employee/salary/?$compute=$all`

**Response**:

```js
{
    "salary": {
        "count": 4,
        "sum": 335000,
        "average": 83750,
        "min": 70000,
        "max": 99000
    }
}
````

If you want to get all the computations for an attribute of type String, you can write:

 `GET  /rest/Employee/firstName/?$compute=$all`

**Response**:

```js
{
    "salary": {
        "count": 4,
        "min": Anne,
        "max": Victor
    }
}
````

If you want to just get one calculation on an attribute, you can write the following:

 `GET  /rest/Employee/salary/?$compute=sum`

**Response**:

`335000`


If you want to perform a calculation on an Object attribute, you can write the following:

 `GET  /rest/Employee/objectAttribute.property1/?$compute=sum`

Response:

`45`  

If you want to get all the computations for an attribute of related entities, you can write the following. The name of the returned property is the path used in the URL:

 `GET  /rest/Company/staff.salary/?$compute=$all`

**Response**:

```json
{
    "staff.salary": {
        "count": 4,
        "sum": 335000,
        "average": 83750,
        "min": 70000,
        "max": 99000
    }
}
```

With the relation attribute alone, `$all` only returns the number of related entities:

 `GET  /rest/Company/staff/?$compute=$all`

**Response**:

```json
{
    "staff": {
        "count": 5
    }
}
```
