##### GETs a list of all vaccinations for a patient. POST (creates) new vaccinations.  
```
/vaccinations/patient/:patientid 
``` 
Accepts:    
GET, POST 
  
##### PUT (modifies) a vaccination for a patient. DELETEs a vaccination for a patient. 
```
/vaccinations/:vaccinationid 
``` 
Accepts:    
PUT, DELETE  
  
##### Gets a list of vaccinations/drugs with relevant information... dose/route/unit etc... 
```
/vaccines
```  
Accepts:  
GET
  
##### GETs and adverse reaction. POST (creates) an adverse reaction. PUT (modifies) and adverse reaction. 
```
/vaccinations/patient/:pateientid/adverse_reactions
```
Accepts:  
GET, POST, PUT

