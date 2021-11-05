# Equipment attributes
| Name          | Type   |                                                                                                          |
|---------------|--------|----------------------------------------------------------------------------------------------------------|
| id            | int    | Unique identifier for the object.                                                                        |
| userId        | int    | Unique identifier for user.                                                                              |
| name          | string | The equipments displayable name. Used for equipment listing.                                             |
| image         | string | image data, represented in a string of bytes.                                                            |
| availableFrom | string | DateTime (Format: YYYY-MM-DDTHH:MM:SS) specifying the start time the equipment is available for renting. |
| availableTo   | string | DateTime (Format: YYYY-MM-DDTHH:MM:SS) specifying the end time the equipment is available for renting.   |
| location      | string | The location the equipment can be retrieved from.                                                        |

# Equipment endpoints

## Get list of equipment

## Get a specific equipment

## Create an equipment

GET: `/api/equipment/`

Creates a new equipment object.

### Parameters

| Name          | Type   |          |                                                                                                                        |
|---------------|--------|----------|------------------------------------------------------------------------------------------------------------------------|
| id            | int    | optional | An identifier will be generated if no value is given. If given a value, the value must be unique across all equipment. |
| userId        | int    | required | An identifier for the user the equipment is rented by. Must be equal to a user's ID.                                   |
| name          | string | required | The equipments displayable name. Used for equipment listing.                                                           |
| image         | string | optional | Image data, represented in a string of bytes.                                                                          |
| availableFrom | string | required | DateTime (Format: YYYY-MM-DDTHH:MM:SS) specifying the start time the equipment is available for renting.               |
| availableTo   | string | required | DateTime (Format: YYYY-MM-DDTHH:MM:SS) specifying the end time the equipment is available for renting.                 |
| location      | string | required | The location the equipment can be retrieved from.                                                                      |

### Returns

Returns a equipment object if the call succeeded.



## Update an equipment



## Delete an equipment
