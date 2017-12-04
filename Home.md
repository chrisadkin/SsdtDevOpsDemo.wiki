A SQL Server data tools project based on the Chinook project which was on codeplex. This is used to illustrate a build pipeline encompassing the following stages:

1. A git webhook in a local repository instigates Jenkins into performing a build
2. The SSDT project is checked out of the local GIT repo
3. msbuild is used to create a DACPAC from the project
4. The DACPAC is deployed to a local SQL Server instance

The use of this repo is detailed in the following blog post:

https://chrisadkin.io/2017/04/25/creating-self-building-sql-server-data-tools-pipelines-using-jenkins-and-git/
