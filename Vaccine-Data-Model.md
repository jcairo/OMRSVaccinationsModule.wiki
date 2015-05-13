```javascript
{
    // A Foreign key/reference the drug table.
    // All drug details name/common names should
    // should be pulled from the drug table.
    "drug_id": "XXXX",
    "indication": "2 mo",
    "dose": 0.1,
    
    // The number in a sequence of vaccinations of this type.
    // ex. is this the first/second/third Polio vaccination.
    "dose_number": 1,
    "dosing_unit": "ml",
    "route": "outer thigh"
    
    // Indicates whether this vaccine is a routine vaccination
    // received by all patients.
    "scheduled": true
}