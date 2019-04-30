Welcome to the WASSGAR wiki!

WASSGAR is a software used to kind of connect Cisco CUCM to salesforce.

Features list :
- During Incoming calls : 
    + Caller name is retrieved from salesforce contact and display on the Cisco phone
    + Caller Salesforce contact page open in the targeted browser (new tab)
- Incoming and outgoing calls : 
    + Calls are logged in the salesforce contact call history

It is composed of 2 part : 
- Server written in java and using the following technologies : 
    + JTAPI for call detection
    + CURRI for alerting name substitution
    + AXL Soap with cucm for provisionning
    + Soap with salesforce for contact info retrieval
    + Web for admin portal (Html, CSS, Javascript and PHP)
- Client written in java for user option selection and displaying salesforce contact
