**-- WIKI CURRENTLY IN WRITING --**

# I) Type
Every JSON record contains a "Type" property, indicating which kind of page it is describing. On the website, there are different types of pages:

"Type" value | Corresponding page
-|-
`Homepage` | The landing page of the website
`Documentation` | A technology documentation entry.
`DocumentationHomepage` | A technology documentation homepage, which also contains an index of all the documentation entries for that technology.
`Tool` | A technology tool entry.
`Tool Homepage` | A technology tool homepage, which also contains an index of all the tool entries for that technology.
`Exercise` | A technology exercise entry.
`Exercise Homepage` | A technology exercise homepage, which also contains an index of all the exercise entries for that technology.

# II) Documentation entry

## II.1) Root level

JSON attribute | Datatype | Description | Example value
-|-|-|-
`Type` | `String` | The type of the entry. Must be set to `"Documentation"` in this case. | `"Documentation"`
`Technology` | `String` | The technology concerned; MPI or OpenMP only so far, although additional technologies will become available in future. | `"MPI"`
`Name` | `String` | The name that will appear on the webpages. | `"MPI_Comm_size"`
`DirectoryName` | `String` | The name of the directory in which the corresponding data.json file is stored. Must be only lowercase letters. | `"mpi_comm_size"`
`SharedDescription` | `Boolean` | Set to true if the documentation entry has the same description regardless of the programming language used, in which only one description will need to be provided. Otherwise, one description per language will be required. | `true`
`Description` | `String` | If SharedDescription is set to true, this attribute is required; it will contain the description to display regardless of the technology selected. If SharedDescription is set to false, this attribute must not exist. | `"MPI_Comm_size does this, it does that..."`
`Categories` | `Array of strings` | The technology categories in which this documentation entry can be put. | `["Non-blocking", "Collective"]`
`Languages` | `Array of objects` | The documentation entries, one per language. | See section 2.2

### II.1.a) Example with a shared documentation

```json
{
    "Type":"Documentation",
    "Name":"MPI_Comm_size",
    "DirectoryName":"mpi_comm_size",
    "SharedDescription":true,
    "Description":"MPI_Comm_size gets the number of MPI processes in the communicator given."
    "Categories":["Topology"]
    "Languages": -- See section II.2) --
}
```

### II.1.b) Example with no shared documentation
```json
{
    "Type":"Documentation",
    "Name":"MPI_Datatype",
    "DirectoryName":"mpi_datatype",
    "SharedDescription":false,
    "Categories":["Datatypes"]
    "Languages": -- See section II.2) --
}
```

## II.2) "Languages" array of objects

Each documentation entry has a `"Languages"` attribute containing an array of objects, each representing the documentation entry for a given language, whose structure is as follows:

JSON Attribute | Datatype | Description | Value
-|-|-|-
`"Language"` | `String` | The language considered; `"C"`, `"FORTRAN-90"` and `"FORTRAN-2008"` only so far, although additional languages will be appended to the list in future. | `"C"`
`"Parameters"` | `Array of objects` | Will be used to generate the "Parameters" section of the page, as well as producing the prototype code snippet when application. If the documentation entry is a function or subroutine, even if it does not accept any parameter, this attribute must be used (as an empty array if no parameter is accepted). | - Too long -
`"Return"` | `Object` | If the documentation entry is a function and thus returns a value, this attribute must exist. It will be used to produce the "Return" section of the webpage. | `{"Name":"comm","Description":"The communicator considered","Type":"MPI_Comm"}`

### II.2.a) Example with a shared documentation

*(Following up on the `MPI_Comm_size` example given earlier)*

```json
[
    {
        "Language":"C",
        "Parameters": -- See section II.3) --,
        "Return":"MPI_SUCCESS if the routine completed successfully."
    },
    {
        "Language":"FORTRAN-90",
        "Parameters": -- See section II.3) --,
    },
    {
        "Language":"FORTRAN-2008",
        "Parameters": -- See section II.3) --,
    }
]
```

### II.2.b) Example with no shared documentation

*(Following up on the `MPI_Datatype` example given earlier)*

```json
[
    {
        "Language":"C",
        "Description":"In C, the MPI_Datatype is of type MPI_Datatype. The list of possible MPI_Datatypes is MPI_INT, MPI_DOUBLE, MPI_C_BOOL etc...",
        "Parameters": -- See section II.3) --,
        "Return":"MPI_SUCCESS if the routine completed successfully."
    },
    {
        "Language":"FORTRAN-90",
        "Description":"In FORTRAN-90, the MPI_Datatype is of type INTEGER. The list of possible MPI_Datatypes is MPI_INTEGER, MPI_REAL, etc...",
        "Parameters": -- See section II.3) --,
    },
    {
        "Language":"FORTRAN-2008",
        "Description":"In FORTRAN-2008, the MPI_Datatype is of type TYPE(MPI_Comm). The list of possible MPI_Datatypes is MPI_INTEGER, MPI_REAL, etc...",
        "Parameters": -- See section II.3) --,
    }
]
```

## II.3) "Parameters" array of object

Functions or subroutines that do accept parameters must provide an array of objects, each representing a parameter, whose structure is as follows:

JSON attribute | Type | Description | Example value
-|-|-|-
`"Name"` | `String` | The name of the parameter. | `"my_comm_size"`
`"Description"` | `String` | The description of the parameter role. | `"The variable in which store the size of the communicator."`
`"Type"` | `String` | The type of the parameter. | `"int"`

### II.3.a) Example

*(Following up on the `MPI_Comm_size` given earlier)

```json
[
    {
        "Name":"comm",
        "Description":"The MPI communicator to query.",
        "Type":"MPI_Comm"
    },
    {
        "Name":"size",
        "Description":"The variable in which store the size of the communicator.",
        "Type":"int*"
    }
]
```