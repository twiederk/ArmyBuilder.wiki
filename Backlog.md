# Goals
* Build Windows desktop application using C# and TDD
  * Create, read, update and delete army
  * Print army on PDF
  * Support multiple users
* Build WebInterface
  * Read and display army
  * Support multiple users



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

