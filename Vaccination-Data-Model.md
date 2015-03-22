```javascript
    {
      // The unique id assigned to this vaccination 
      // in the vaccinations table. This will not be present
      // if the vaccination is a template, and has no details
      // associated.
      // If provider adds information to the template, such as scheduled date,
      // we will assign an id to the vaccination.
      "_id": "54f88ccdefe294237482eb5f",
        
      // A reference to the template in the vaccines/drug table.   
      // This acts a proxy for whether the vaccine is routine/scheduled
      // or not. If the property isn't present its non-routine/non-scheduled.  
      "_template_id": "1000", 

      // The id of the user who administered the vaccination.
      "provider_id": "BBBB",

      // The id of the person who scheduled the vaccination.
      // only available if the vaccine was scheduled before provision.
      "scheduler_id": "CCCC",

      // Name of the vaccine.
      "name": "DPT",
      
      // Can potentially be a range (ex. Birth to 1 yo)
      "indication": "2 mo",
      
      // The 
      "dose": 0.1,
      "dosing_unit": "ml",
      "route": "outer thigh",

      // Whether the vaccination has been given to the patient.
      "administered": true,

      "administration_date": "2014-10-01",
      "scheduled_date": "2014-10-01",
      "body_site_administered": "Site",
      
      // The number in a sequence of vaccinations of this type.
      // ex. is this the first/second/third Polio vaccination.
      "dose_number": 1,
      "lot_number": 1000,
      "manufacture_date": "2014-01-01",
      "expiry_date": "2016-01-01"
      
      // Whether an adverse reaction occurred and the details.
      "adverse_reaction": true,
      "reaction_details": {
          "date": "2014-10-01",
          "adverse_event": "162265",
          "grade": "160754",
          "manufacturer": "P. Corp.",
          "lot_number": "5",
          "expiry_date": "2015-01-01",
          "manufacture_date": "2013-01-01"
          },


    }
```