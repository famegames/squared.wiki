# FAME GAMES OFFICE STANDARDS

### **CONTENTS**

* Introduction	
* Coding Standards
* Resource Naming	
* Variable Naming	
* Constants	
* Instances	
* Brackets	
* Versioning	
* Programming Dictionary	
* Variable Naming	
* State	
* Commenting	


**Introduction**

Every programming team needs a set of standards to ensure that processes are followed out efficiently and effectively.

## **Coding Standards**

**Resource Naming**

All resources will be named starting with the appropriate prefix for their type, and an underscore.

* Spites:    spr_
* Paths:     pth_
* Scripts:   scr_
* Objects:   obj_
* Parents:   par_
* Particles: prt_
* Rooms:     rm_

This will allow an object to share the same name as its sprite, making it much easier to identify which sprite goes with which object.

**Variable Naming**

All variable names will follow the standards set by the programming dictionary, and use [camelCasing](https://en.wikipedia.org/wiki/Camel_case).

**Constants**

Constants will be deemed by using ALL CAPS, and shall use underscores to identify multiple words.

**Instances**

Any variable containing an instance id, shall begin with a capital letter.

**Brackets**

All brackets will begin immediately following the statement on the same line.
All brackets will end on a new line, with one indentation from the beginning statement.

**Versioning**

All changes will be categorized into three sections, rule, feature, and system, listed in increasing difficulty to change. For any rule or small feature change the third version place will be changed. For example 1.1.1 to 1.1.2. For any large feature, or system change, the second version place will be changed. For example 1.1.1 to 1.2.0. For an even larger change the first version place will be changed.

A game will be categorized as “Alpha” until it is playable, and the code has been checked once for efficiency upgrades.
After the “Alpha” stage a code will be categorized as “Beta” until all of its major features are implemented.

- 0.x = Alpha (Basic functions are being programmed)
- 1.x = Beta  (Game is playable but may be missing features)
- 2.x = Full  (All features are programmed, working out bugs)
- 3.x = Release (Game is fully programmed, ready for enhancements)

[Here](https://semver.org/) are additional, important notes on semantic versioning.

**Programming Dictionary**

The words chose to in programming have to be very concise, and descriptive, in order to make the reading of code as easy as possible. Here we have created a list of commonly used words in the game developing process, and for what situations they should be used.

**Variable Naming**

Having concise descriptive names for variables is very important, because their task need to be identified using only one to two words.

**State**

Variable referring to the state of an instance, should be used when only one state is possible at a time.

**Commenting**

[Help Commenting](https://docs.yoyogames.com/source/dadiospice/002_reference/001_gml%20language%20overview/401_19_comment.html)