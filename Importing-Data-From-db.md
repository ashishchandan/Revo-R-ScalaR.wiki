sConnectionStr <- "Driver={SQL Server};Server=win-database01;
Database=TestData;Uid=mktest;Pwd=sqlpwd;"
claimsSQL = "SELECT * FROM claims"
claimsDS <- RxOdbcData(sqlQuery = claimsSQL,
connectionString=sConnectionStr)
claimsFile <- RxXdfData("claimsFromODBC.xdf")
rxImport(claimsDS, claimsFile, overwrite=TRUE)
rxGetInfo(claimsFile, getVarInfo=TRUE, numRows=10)



OR


sConnectionStr <- "Driver={SQL Server};Server=win-database01;
Database=TestData; Uid=mktest; Pwd=sqlpwd;"
claimsDS2 <- RxOdbcData(table="claims",
connectionString=sConnectionStr)
claimsFile <- RxXdfData("claimsFromODBC.xdf")
rxImport(claimsDS2, claimsFile, overwrite=TRUE)
rxGetInfo(claimsFile, getVarInfo=TRUE, numRows=10)

