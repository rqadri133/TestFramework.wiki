Test Framework Model

The Test Framework Model is an enhancement of current testing model at CG group which was implemented by Infosys. There’s a need of this framework because of continuous data transformation and transition need between one or more end point nodes through different DTS Tools like SSIS and informatics or other ETL services. This Test Data Transformation portal provides segregated based testing and will ensure that every requirement has been mapped correctly between end points.

1)	The Test Framework will provide expression based data segregation scenario files
2)	The Test Framework will  provide multiple attempted test results comparison
3)	The Test framework will also provide generation of Test Scripts and queries.


•	The Test UI will be angular JS UI  
	Login To Framework Settings
	Select and Apply to CRD Test 
	Add a new Test Case Name with CRD number and submit to Go another page view where you can add the confluence link for the CRD 
	Click Next will take you to Scenarios Page where you can create expressions or Queries to Look for Scenarios, Click on Process will find out all the available scenarios you just added to Test Case and will generate results view of what scenarios exist or not if the scenario not found you can click generate button and this will create the data for the missing scenarios.
	Click Next will take you to Apply Query Grid with the Following Fields 
1)	Source Column 
2)	Target Column 
3)	Mapping Logic 
4)	Active 

	Create Expression and Attached to the Corresponding Mapping Logic 
	Expression Language Tokens
Tokens 

1)	@ ( Value Should be)
2)	^ ( ELSE IF)
3)	*  FunctionNameQueryEval(ParameterEval1, ParameterEval2)  ( The Functions You have defined in the DB ( It’s a FunctionCode(braces parameterColumnname with the same table prefix defined in Query)   

For example 
INSTRUMENT.SOME_IND = ‘Y’ @ ‘FDFFD’ ^ INSTURMENT.SOME_IND = : FuncCode132323(ColumnNamFromQuery)


@	The Value Should be
^	ELSE IF 
 : FunctionCode for example func1234	The Evaluation result from function after colon for any complex logic 
	
	
	
NT.DSFDFDF = ‘JRKTRTT’ THEN ‘LIKRO’   
The above will transform as INSTRUMENT.KIOT = ‘rtrtr’ @ ‘LIKOT’ and the other is ^ means else if condition  

So for example the maximum for any column 

The: Colon followed up by Scalar Function Name which the model will run all scripts first for function verification 





 
         













 	








  


	

