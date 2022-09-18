## # IssueTrackingDB.dbo.OutstandingIssuesForAllProducts


**Author:**		Gaetan Pascreau

**Create date:** 2022-09-16

**Description:**	Get all outstanding issues from all products.

**Parameters:**		
none.

**Example:**
* Simply run the procedure, without entering any parameter.
* In the present case, it will return a list of 20 outstanding issues coming from all versions of all products, ordered by product name, then by version name, then by OS name, then by issue date.

=============================================

## # IssueTrackingDB.dbo.OutstandingIssuesForAProductInAllVersions


**Author:**	Gaetan Pascreau

**Create date:** 2022-09-16

**Description:**	Get all outstanding issues for a product in all of its versions.

**Parameters:**	
* @Product - (part of the) name of the product. Accepts nulls.

**Example:**
* Execute the stored procedure.
* In the newly opened window, enter "wannabe" as the value for the @Product parameter.
* Click OK to run the procedure.
* The procedure will search for any issue whose IssueName contains "wannabe".
* The procedure will return a list of 8 outstanding issues for the product "Day Trader Wannabe", ordered by version name, then by OS name, then by issue date.

=============================================

## # IssueTrackingDB.dbo.OutstandingIssuesForAVersionOfAProduct


**Author:**	Gaetan Pascreau

**Create date:** 2022-09-16

**Description:**	Get all outstanding issues for a specific product in a specific version.

**Parameters:**	
* @Product - (part of the) name of the product. Accepts nulls.
* @Version - version of the specified product (ex : 1.0). Accepts nulls.

**Example:**
* Execute the stored procedure.
* In the newly opened window, enter: "wannabe" as the value for the @Product parameter, and "1.2" as the value for the @Version parameter.
* Click OK to run the procedure.
* The procedure will search for any issue whose IssueName contains "wannabe" and whose VersionName is 1.2.
* The procedure will return a list of 4 outstanding issues for the product "Day Trader Wannabe" in version 1.2, ordered by OS name, then by issue date..

=============================================

## # IssueTrackingDB.dbo.OutstandingIssuesForAProductInAllVersionsWithinDateRange


**Author:**	Gaetan Pascreau

**Create date:** 2022-09-16

**Description:**	Get all outstanding issues within a date range, for a product in all of its versions.

**Parameters:**	
* @Product - (part of the) name of the product. Accepts nulls.
* @StartDate - date opening the range of IssueDate in which we look for the issue. Use the yyyy-mm-dd format. Accepts nulls.
* @EndDate - date closing the range of IssueDate in which we look for the issue. Use the yyyy-mm-dd format. Accepts nulls.

**Example:**
* Execute the stored procedure.
* In the newly opened window, enter: "overlord" as the value for the @Product parameter, "2022-01-01" as the value for the @StartDate parameter, and "2022-9-30" as the value for the @EndDate parameter.
* Click OK to run the procedure.
* The procedure will search for any issue whose IssueName contains "overlord" and whose IssueDate is comprised between "2022-01-01" and "2022-09-30".
* The procedure will return a list of 4 outstanding issues for the product "Investment Overlord" for the 01/01/2022 - 09/30/2022 period, ordered by version name, then by OS name, then by issue date..