Welcome to the sc2-project-template wiki!

### Motivation
When we create maps, we sometimes refer to other people's maps. 
Especially in the development of more complex Campaign/Mod, may even go to the official Campaign/Mod. Official data organization is well organized, but due to the amount of data is too large, it is easy to get lost in the ocean of these data.

For example: when you create a catalog entry "CActorUnit - Marine" in StarCraft DataEditor:
```
<Catalog>
    <CActorUnit id="Marine">
    </CActorUnit>
</Catalog>
```
How do you know what entry this entry inherits? One very inefficient way is: 

1. Open ActorData.xml in your map, search and close
2. Open ActorData.xml in mod Swarm, search and close
3. Open ActorData.xml in mod Liberty, search and close
4. Open ActorData.xml in mod Core, search and close

This project providing set of XQuery/XPath scripts to help you analyze entry hierarchy and And quickly find the found entry.
For the example above, we can get the following result view automatically:

![oxygenxml-xpath-result-view.PNG](oxygenxml-xpath-result-view.PNG)

The first line is current entry, the second is parent entry of current entry, and so on. 
You can click the result record to navigate specified file and jump to specified line.

### How to use it

Install Oxygen XML Editor (The version I use is 19.0).

Use MPQEditor or CASCExplorer unpack SC2 (The SC2 version not necessary 2.0.6.25180, it can be the latest). Make sure the unpacked directory structure after unpacked is like this:  
```
D:\starcraft2-2.0.6.25180-extracted\mods  
D:\starcraft2-2.0.6.25180-extracted\mods\Core.SC2Mod  
D:\starcraft2-2.0.6.25180-extracted\mods\Liberty.SC2Mod
D:\starcraft2-2.0.6.25180-extracted\mods\Swarm.SC2Mod
```
Unzip sc2-project-template-master.zip to arbitrary folder and double click sc2-project-template.xpr in that folder to open Oxygen XML Editor. 

Add your map and mods folders to the project, and then the project view will be like this

![oxygenxml-project-view.png](oxygenxml-project-view.png)

Edit the configuration.xml  
```
    <configuration>
       <mod href="file:/D:/starcraft2-2.0.6.25180-extracted/mods/Core.SC2Mod/"/>
       <mod href="file:/D:/starcraft2-2.0.6.25180-extracted/mods/Liberty.SC2Mod/"/>
       <mod href="file:/D:/starcraft2-2.0.6.25180-extracted/mods/Swarm.SC2Mod/"/>
       <mod href="file:/D:/TestMap.SC2Map/"/>
    </configuration>
```
The mods path above represent parent mods, the mods below represent sub mods, and the last one are the map currently developing.

Open XPath Builder View, select XPath 3.0 

![oxygenxml-open-xpath-builder.PNG](oxygenxml-open-xpath-builder.PNG)

In xquery folder there are three XQuery scripts:

|--|--|--|
| entry-ancestor-or-self.xquery | Find ancestor-or-self of current entry |
| entry-children.xquery | Find children of current entry |
| entry-descendant.xquery | Find descendant of current entry |
  
Because we want to calculate the parent level of the entry &lt;CActorUnit id = "Marine"&gt;, double click entry-ancestor-or-self.xquery to open it.

Copy all lines except the line beginning with declare namespace *** to XPath Builder View. (You can also add this code to favorite list)

![oxygenxml-xpath-builder.PNG](oxygenxml-xpath-builder.PNG)

Open the file you want to analyze in mod or map, eg: D:/TestMap.SC2Map/Base.SC2Data/GameData/ActorData.xml, select &lt;CActorUnit id = "Marine"&gt;

![oxygenxml-select-cactorunit.PNG](oxygenxml-select-cactorunit.PNG)

Click the Execute XPath button on the XPath Builder View and the search results will appear in the ResultView.

![oxygenxml-xpath-result-view.PNG](oxygenxml-xpath-result-view.PNG)