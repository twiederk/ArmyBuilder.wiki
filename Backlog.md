# Goals
* Build Windows desktop application using C# and TDD
  * Create, read, update and delete army
  * Print army on PDF
  * Support multiple users
* Build WebInterface
  * Read and display army
  * Support multiple users



# Know-How
* Udemy Business: C# Masterclass
  * Common understanding of C#
    * Chapter 1+: Introduction, Overview of Visual Studio, DataTypes And Variables
  * How to build GUI
    * Chapter 13: WPF - Windows Presentation Foundation
    * Chapter 14: WPF Project - Currency Converter - Part 1
    * Chapter 16: WPF Project - Currency Converter - Part 2
    * Chapter 18: WPF Project - Currency Converter with GUI Database and API - Part 3
  * Database
    * Chapter 17: Linq
  * TDD
    * Chapter 23: Unit Testing - Test Driven Development TDD
* Cloud database
  * How to setup, connect and retieve data
  * [Azure SQL Database Essentials | Microsoft Learn](https://learn.microsoft.com/en-us/shows/azure-sql-database-essentials/)
  * https://learn.microsoft.com/en-us/azure/azure-sql/database/quickstart-content-reference-guide?view=azuresql
* Read about Sync (see email)
  * [Synchronizing Databases Using Microsoft Sync Framework](https://www.c-sharpcorner.com/article/synchronizing-databases-using-microsoft-sync-framework/)
* Analyse current architecture
  * [Architect your Azure solutions](https://portal.azure.com/#view/Microsoft_Azure_Resources/QuickstartTutorialBlade/checklistId/get-started-with-azure/sectionId/get-started-navigating-the-portal/lessonId/get-started-navigating-azure-portal)
* [Herstellen einer Verbindung mit einer Instanz von Azure SQL-Datenbank mithilfe von .NET und der Microsoft.Data.SqlClient-Bibliothek und deren Abfrage](https://learn.microsoft.com/de-de/azure/azure-sql/database/azure-sql-dotnet-quickstart?view=azuresql&tabs=visual-studio%2Cpasswordless%2Cservice-connector%2Cportal)
* [Verwaltete Identitäten für transparente Datenverschlüsselung mit kundenseitig verwaltetem Schlüssel](https://learn.microsoft.com/de-de/azure/azure-sql/database/transparent-data-encryption-byok-identity?view=azuresql&WT.mc_id=Portal-SqlAzureExtension)
* [Authorize database access to SQL Database, SQL Managed Instance, and Azure Synapse Analytics](https://learn.microsoft.com/en-us/azure/azure-sql/database/logins-create-manage?view=azuresql#authentication-and-authorization)
* [Neuer Name für Azure Active Directory](https://learn.microsoft.com/de-de/entra/fundamentals/new-name)
* [Use service principals & managed identities in Azure DevOps](https://learn.microsoft.com/en-us/azure/devops/integrate/get-started/authentication/service-principal-managed-identity?view=azure-devops&wt.mc_id=searchAPI_azureportal_inproduct_rmskilling&sessionId=55c08ba4de4d445a953c816f61ba3e12)
* [Connect to and query Azure SQL Database using .NET and the Microsoft.Data.SqlClient library](https://learn.microsoft.com/en-us/azure/azure-sql/database/azure-sql-dotnet-quickstart?view=azuresql&tabs=visual-studio%2Cpasswordless%2Cservice-connector%2Cportal)
* [Azure Architecture Center](https://learn.microsoft.com/en-us/azure/architecture/?wt.mc_id=rmskilling_az_onboarding_showebpage_gdc)



# Project Setup
* Setup solution with two projects
  * ArmyBuilder
    * Add sqlite
    * Add dapper (ORM)
    * Add dependency injection and verify with test class
  * ArmyBuilder.Test
    * Add FluentAssertions



# GUI
* Always display current point value of army
* Create army by choosing army list
* Add units to army. Units have a name. 
* Add character, regiment, war machine, monster to unit



# Database
* Create 2nd database user with ready only access



# Rulesystem
* Create own magic system
  * Spells are like magic items, they provide extra power for additional point costs
  * for each level a spell caster can buy a spell
  * "Schädelplatzer-Test"!?
* Rework magic items
* Connect points to profile
  * exponential growth of point cost?
  * base profile and elite profile
* What is good and needs no rework
  * Movement
  * Shooting, including special war machines rules
  * Hand-to-Hand
* Make project together with Markus
* Check other rules systems, including modern rules of Warhammer Fantasy and 40K

