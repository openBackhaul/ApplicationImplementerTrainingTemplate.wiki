2022-10-20 | 10:00 EST | **14:00 UTC** | 15:00 BSR | 16:00 CEST | 17:00 EEST | 20:30 IST |

Duration: 1h

Web Conference: [link](https://teams.microsoft.com/l/meetup-join/19%3ameeting_YTI4ZmY0OTktOTUxMy00ZGRlLTg1MTQtYWZmZTE0NDI0YzI5%40thread.v2/0?context=%7b%22Tid%22%3a%229744600e-3e04-492e-baa1-25ec245c6f10%22%2c%22Oid%22%3a%22bf2e90af-100b-4f10-a9c9-f22cf34b2f33%22%7d)

# Agenda

## Updates 

**Update#1 :**

* In the shared OAS specification file , in the schema definition for all the attributes related to "address" , domain-name was also included as an option.
Currently , the generic npm packages for ApplicationPattern and BasicServices version 1.0.0 has implementation that doesn’t consists of dealing with the domain-name.The concepts related to domain-name will be added in version 2.0.0.So , after finishing the activity provided for integrating basic services , few of the basic services might have not worked as expected.Hence , removed the domain-name attribute from the specification in the main application implementers training template and other replicated repositories.

* **Reference :** https://github.com/openBackhaul/ApplicationImplementerTrainingTemplate/issues/13

* Additionally , for the repository provided for Mentopolis , since already they started the activity , in the server side stub too included this changes.

* **Reference :** https://github.com/openBackhaul/M-ApplicationAbbreviationExtractor/issues/34

**Update#2 :**

* In the shared OAS specification file , the uuids are modelled based on the proposals intended for version 2.0.0. And since the generic npm package for BasicServices version 1.0.0 doesn’t have implemented for this latest uuid , the following two basic services will not work , 
1. register-yourself
2. update-operation-key

In the configuration JSON file and openApi.yaml file , if we change the uuid and regular expression that corresponds to this new uuid structure , then this will be resolved. But for now , this is fine.

## Q/A

**Question#1**

* https://github.com/openBackhaul/M-ApplicationAbbreviationExtractor/pull/31#discussion_r998172263

**Clarification**
      
* In the roadmap , in the Dependencies and Initial Configuration --> Read Authorization
we have the details included , https://github.com/openBackhaul/ApplicationPattern/blob/develop/doc/ImplementingApplications/ConceptOfAuthenticationAuthorization/ConceptOfAuthenticationAuthorization.md

## Feedback

**Feedback#1**
     
It would be better , if we automate the "Dependencies and initial configuration"

![image](https://user-images.githubusercontent.com/62344562/196979621-6dec0bd9-8c3e-4a72-ba3b-77cb7cb0a502.png)

**Feedback#2**
    
Require access to test environment to deploy and test the applications.

## Issue tracking



END OF THE MEETING


