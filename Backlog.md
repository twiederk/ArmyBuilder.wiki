# Goals
* Build Windows desktop application using C# and TDD
  * Create, read, update and delete army
  * Print army on PDF
  * Support multiple users
* Build WebInterface
  * Read and display army
  * Support multiple users



# Know-How
* Learn how to create cloud database
* Learn to connect to cloud database and retrieve data. 
* Learn Drag'n'Drop in C#
* Analyse Drag'n'Drop in web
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



# Project Setup
* Setup solution with two projects
  * ArmyBuilder
    * Add sqlite
    * Add dapper (ORM)
    * Add dependency injection and verify with test class
  * ArmyBuilder.Test
    * Add FluentAssertions



# Deployment
* Bug: ClickOnce overwrites the database during updating the application



# Architecture
* Where to store which data?
  * READ ONLY: army books containing units with profile and equipment
  * CRUD: army
* Use sync framework to sync local and cloud database



# GUI
* Always display current point value of army
* Create army by choosing army list
* Add units to army. Units have a name. 
* Add character, regiment, war machine, monster to unit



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

