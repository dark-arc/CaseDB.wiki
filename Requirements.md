# CaseDB
## Model Requirements
### Person
 - Name between 5 - 200, Required, alphanumeric
 - A person may be linked to many events and each link will have a category
 - Only one birth event 
 - Only one death event
 - Numerous fields for description (ics, weight, height). The purpose of this field is to provide a rough description rather than an accurate (anatomical) profile, as this is the case fields will be generic and not specific.  

### Marks
Marks are a more flexible way of describing a person. The usefulness should come from the marks themselves being generic (for example a mark called "atrophic scar" could be created). When linked to a person this will be combined to two other fields `location` and `description`. The design of this system was inspired by trying to find a way to provide generic attributes while still allowing them to be searchable within the database. 
 - A mark has only a name
 - A mark is a hierarchical entry i.e. `medical->scar->atrophic` or `aesthetic->tattoo->gang->gang_name`

Marks have a link with the people model which will describe the location and description of the mark. 

### Event
Events are the base element of the site. They will describe the narrative of a persons life (through their links with people) or the events of a case (through their link with `case_file`). An event should be as atomic as possible. For example, in the case of hostage takings there are often reports that have times down to the minute and for these to be understood the system must reflect that. Other events like births should be correct to the day. 
 - Empty tag line displays first sentence of body
 - Tag line with text shows tag line
 - Brief is longer than 100 chars
 - Tag line between 20 - 100
 - Events provide a narrative for a persons life and a case file, as such it would be best if they were always ordered by date. 

### Case File
A casefile can be thought of as a container for a set of events that are linked. This provides the narrative for the case. People cannot be linked directly to a case, this will happen automatically by linking them to events. 
 - Name between 5 - 50, Unique, Required, alphanumeric
 - Brief between 50-500, Required, Markdown
 - Events Unique