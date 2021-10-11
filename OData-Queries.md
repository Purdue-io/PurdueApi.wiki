>The OData protocol enables the creation and consumption of REST APIs, which allow resources, identified using URLs and defined in a data model, to be published and edited by Web clients using simple HTTP messages. It shares some similarity with JDBC and ODBC but OData is not limited to relational databases.

Put simply, OData allows one to write relational database-style queries in a RESTful manner. Purdue.io exposes its catalog data via an OData endpoint. It's recommended that you read up on the exposed [[OData Entities|OData-Entities]] before continuing on this page.

# Common OData Operations

**$filter**: Similar to an SQL `where` clause, this allows you to filter entities by the data contained in their properties.

**$select**: Similar to an SQL `select` clause, this allows you to perform a projection and only return a subset of the data selected.

**$expand**: Similar to an SQL `join`, this allows you to include related entities along with those you have queries.

**$orderby**: Similar to an SQL `order by`, this allows you to sort the resulting data.

# OData Endpoints

There exists an OData endpoint for each [[OData Entity|OData-Entities]] exposed by Purdue.io. 

* https://api.purdue.io/odata/Terms
* https://api.purdue.io/odata/Subjects
* https://api.purdue.io/odata/Courses
* https://api.purdue.io/odata/Classes
* https://api.purdue.io/odata/Sections
* https://api.purdue.io/odata/Meetings
* https://api.purdue.io/odata/Instructors
* https://api.purdue.io/odata/Campuses
* https://api.purdue.io/odata/Buildings
* https://api.purdue.io/odata/Rooms

These endpoints can all be queried using the OData operations above.

# Example Queries

## Courses

**Listing of all courses in the CS subject:**  
[/odata/Courses?$filter=Subject/Abbreviation eq 'CS'&$orderby=Number asc](https://api.purdue.io/odata/Courses?$filter=Subject/Abbreviation%20eq%20%27CS%27&$orderby=Number%20asc)

**Listing of all 300 level SPAN courses:**  
[/odata/Courses?$filter=Subject/Abbreviation eq 'SPAN' and Number ge '30000' and Number le '39999'&$orderby=Number asc](https://api.purdue.io/odata/Courses?$filter=Subject/Abbreviation%20eq%20%27SPAN%27%20and%20Number%20ge%20%2730000%27%20and%20Number%20le%20%2739999%27&$orderby=Number%20asc)

**Listing of all courses with the word "Algebra" in the title:**  
[/odata/Courses?$filter=contains(Title, 'Algebra'))](https://api.purdue.io/odata/Courses?$filter=contains(Title,%20%27Algebra%27))

**Course and all Classes, Sections, and Meetings of CS180:**  
[/odata/Courses?$expand=Classes($expand=Sections($expand=Meetings))&$filter=Subject/Abbreviation eq 'CS' and Number eq '18000'](https://api.purdue.io/odata/Courses?$expand=Classes($expand=Sections($expand=Meetings))&$filter=Subject/Abbreviation%20eq%20%27CS%27%20and%20Number%20eq%20%2718000%27)

## Classes

**All classes, sections, meetings that meet in CL50 room 224:**  
[/odata/Classes?$expand=Sections($expand=Meetings)&$filter=(Sections/any(s: s/Meetings/any(m: m/Room/Building/ShortCode eq 'CL50'))) and (Sections/any(s: s/Meetings/any(m: m/Room/Number eq '224'))))](https://api.purdue.io/odata/Classes?$expand=Sections($expand=Meetings)&$filter=(Sections/any(s:%20s/Meetings/any(m:%20m/Room/Building/ShortCode%20eq%20%27CL50%27)))%20and%20(Sections/any(s:%20s/Meetings/any(m:%20m/Room/Number%20eq%20%27224%27))))

## Sections

**All Sections with more than 20 students enrolled and more than 5 seats available:**  
[/odata/Sections?$filter=Type eq 'Lecture' and Enrolled gt 20 and RemainingSpace gt 5](https://api.purdue.io/odata/Sections?$filter=Type%20eq%20%27Lecture%27%20and%20Enrolled%20gt%2020%20and%20RemainingSpace%20gt%205)