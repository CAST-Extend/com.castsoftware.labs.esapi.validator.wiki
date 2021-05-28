Welcome to the com.castsoftware.labs.esapi.validator wiki!
>Warning: The Extension described in this document is delivered as-is. This Extension is made available by CAST User Community and governed by Open Source License. Please consider all necessary steps to validate and to test the Extension in your environment before using it in production.        
The extension is published under GNU LGPL v3 open source license

# Table of content
- [Introduction](#introduction)
- [In what situation should you install this extension?](#situation)
- [CAST AIP versions compatibility](#AIPcompatibility)
- [Supported DBMS servers](#SupportedDBMS)
- [Configuration instructions](#Configuration)
- [Operation instructions](#Operation)
   - [Source preparation and analysis configuration instructions](#preparation)
   - [Analysis processing](#Analysis)
   - [Checks to be performed upon analysis](#Checks)
- [What results can you expect?](#expect)
   - [List of quality rules](#rules)
- [Known issues](#KnownIssues)
- [Limitations and potential enhancements](#Limitations)
- [Release Notes](#RNs)

<a name="introduction"></a>
# Introduction 
This extension provides a blackbox file defining additional `sanitization methods` for the library `OWASP Java HTML Sanitizer`.  


<a name="situation"></a>
# In what situation should you install this extension?
When using AIP 8.3.34 or below, and your JEE application uses OWASP ESAPI Validator interface to sanitize tainted input, and you want to enable User input check Data flow analyzer with accurate results : sanitized data flows will be no more reported as violation.       
For AIP 8.3.35 and above, this extension is not required anymore, as the definition is now integrated in the standard configuration.   


How can one notice such a configuration is required ?
* In the Dashboard, at the end of the analysis      
When a violation for any of the 50 dataflow rule shows a flow stack comprising call to OWASP ESAPI Validator methods "getValidate*" to neutralize the tainted input.        

* In the SecurityAnalyzer log     
For instance, the log could OWASP ESAPI Validator methods used by the application, but not defined.     
The section to look for is starting with the message:    

2021-05-16 12:15:20,442 INFO  SecurityAnalyzer.BlackboxDynamic BlackboxInputsAndTargets **Method without neither implementation nor definition:**
![Log extract](https://raw.githubusercontent.com/CAST-Extend/com.castsoftware.labs.esapi.validator/main/SecuLogExtractNeither.png)

 
<a name="AIPcompatibility"></a>
# CAST AIP versions compatibility

This extension is compatible with **all AIP versions from 8.3.3** till 8.3.34.  
It should not be used with AIP 8.3.35, and above.    

<a name="SupportedDBMS"></a>
# Supported DBMS servers

This extension is compatible with the following DBMS servers (hosting the Analysis Service):

| CAST AIP release       | CSS3 | CSS4 | PG on Linux |
| -----------------------|:----:|:------:|:--------: |
| All supported releases |   ![Supported](https://github.com/CAST-Extend/resourceALT/blob/master/check.png)  |    ![Supported](https://github.com/CAST-Extend/resourceALT/blob/master/check.png)   |    ![Supported](https://github.com/CAST-Extend/resourceALT/blob/master/check.png)    | 


<a name="Configuration"></a>
# Configuration instructions

Once registered, this extension is integrated to the normal process of CAST analysis.

<a name="Operation"></a>
# Operation instructions

<a name="preparation"></a>
## Source preparation and analysis configuration instructions
Follow the process described in [Dataflow SME kit](https://extend.castsoftware.com/V2/packages/com.castsoftware.labs.dataflow.sme.kit)

<a name="Analysis"></a>
## Analysis processing

Analysis will be conducted as follow:       
Follow the process described in [Dataflow SME kit](https://extend.castsoftware.com/V2/packages/com.castsoftware.labs.dataflow.sme.kit)

<a name="Checks"></a>
## Checks to be performed upon analysis

As for any analysis, the following checks must be performed in order to ensure correct results:       
* Check the logs described below:     
**SecurityAnalyzer.log**     
1) Check that the custom blackbox named **`OWASP_ESAPI_Validator_1.0.0`** (version will vary) has been loaded correctly as follow:              

2021-05-23 02:29:49,611 INFO  CastIL.Application AddBlackbox **Adding blackbox** C:\ProgramData\CAST\CAST\Extensions\com.castsoftware.labs..1.0.0\configuration\blackboxes\OWASP_ESAPI_Validator.blackbox.xml    
2021-05-23 02:29:49,613 INFO  CastIL.Blackboxes.BlackBoxHelper Validate **Validating OWASP_ESAPI_Validator_1.0.0**

No other message is displayed when DataflowRunner loads such blackbox file defining sanitization methods.     


<a name="expect"></a>
# What results can you expect?

For JEE applications using OWASP ESAPI Validator, the result will be accurate results.

<a name="rules"></a>
## List of quality rules

none


<a name="KnownIssues"></a>
# Known issues

- none

<a name="Limitations"></a>
# Limitations and potential enhancements

- methods using generics parameter are not yet defined.    

<a name="RNs"></a>
## Release Notes

## Version 1.0.0 Release Notes
* Initial publication
* Defines as sanitization **15 methods** of **1 class**

## Version 1.1.0 Release Notes
for future release, if any    
