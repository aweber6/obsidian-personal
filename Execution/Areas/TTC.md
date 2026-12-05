---
type: area-map
domain: health
---
## Appointment List
>[!done]+ Upcoming
>```dataview
>TABLE date
>FROM "Atlas/Reference Notes - Doctor Appointments"
>WHERE type = "doctor-appointment" AND status = "upcoming" AND care-area = "TTC"
>SORT date ASC
>```

>[!cite]- Complete
>```dataview
>TABLE date
>FROM "Atlas/Reference Notes - Doctor Appointments"
>WHERE type = "doctor-appointment" AND status = "complete" AND care-area = "TTC"
>SORT date DESC
>```


## Projects
>[!abstract]+ Active Projects
>```dataview
>TABLE  status, date-start, end-date
>FROM "Execution/Projects/"
>WHERE contains(area, this.file.link) AND status = "active"
>SORT date-start ASC
>```
# Appointment Log
>[!check]- Appointments
> ## Upcoming Appointments
>```dataview
>TABLE provider, appointment-type, location, date
>FROM "Atlas/Reference Notes - Doctor Appointments"
>WHERE type = "doctor-appointment" AND status = "upcoming"
>SORT date ASC
>```
> ## Previous Appointments
>```dataview
>TABLE date
>FROM "Atlas/Reference Notes - Doctor Appointments"
>WHERE type = "doctor-appointment" AND status = "complete"
>SORT date ASC
>```
## Reference
>[!info]+ 
>```dataview
>TABLE
>FROM "Atlas/Support Notes - Area"
>WHERE contains(area, this.file.link)
>```
# Links
- [Cycle Tracking](https://docs.google.com/spreadsheets/d/1fQARQbe53VlcdqWmDP6g_b23L5Zo465Hr0kgKCFiFHE/edit?gid=0#gid=0)
- https://docs.google.com/spreadsheets/d/1QIosJrF3kVjwIIpnN0u_Dvn7a2gv_8AH/edit?usp=sharing&ouid=117395226435737075558&rtpof=true&sd=true

