# CaseDB Testing
## Model Requirements
### Person
 - Name between 5 - 200, Required, alphanumeric
 - Only one birth event
 - Only one death event

### Event
 - Empty tag line displays first sentence of body
 - Tag line with text shows tag line
 - Brief is longer than 100 chars
 - Tag line between 20 - 100

### Case File
 - Name between 5 - 50, Unique, Required, alphanumeric
 - Brief between 50-500, Required, Markdown
 - Events Unique
 - Events in date order `default_scope { order(created_at: :desc) }`