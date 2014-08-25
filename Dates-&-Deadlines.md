## Goals
* To get people to know what it feels like to be here.
## Web Enhancement Goals
* Consistent look and messaging with email
Fields
* Date-time (Time optional. 12:00 AM = no time).
* Title (30 characters)
* Link (optional)
* Category (Information Session, Open House, Applying, Office Hours, Misc.)
* Display on Admissions homepage

Velocity Format
* Foreach /system-data-structure/event display date

CSS
p.uppercase {text-transform:uppercase;} // Converts Aug to AUG

$_DateTool.whenIs($eventDate).minutes           -> -730
Returns a ComparisonDateTool.Comparison between the result of DateTool.getCalendar() and the specified date.
http://velocity.apache.org/tools/devel/javadoc/org/apache/velocity/tools/generic/ComparisonDateTool.html