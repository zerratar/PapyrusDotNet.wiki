Welcome to the PapyrusDotNet wiki!

PapyrusDotNet v2.0 - 2015-11-18 
===============================
Now that Fallout 4 has been released, I thought it is time to get my coding gloves on and get PapyrusDotNet to work with the new Papyrus Version that is released together with this new Bethesda Title. First of all, the new version seem to have a couple of new opcodes that are very much interesting. They are all pointing at to support structs now. Which opens up for some new cool features that is MUST-HAVE in PapyrusDotNet.

For this sake, I've started (since 2015-11-17) rewriting PapyrusDotNet from scratch adding a new project PapyrusDotNet.PapyrusAssembly. This project's purpose aims to be similar to Mono.Cecil; Except it will aim for Papyrus and not CLR Assemblies.

Sometime in the upcoming days I will start commiting my work here on github. The new responsibilities will be:

PapyrusDotNet - Convert CLR Assembly into Papyrus Assembly
PapyrusDotNet.CoreBuilder (Name may change) - Convert Papyrus Assembly into CLR Assembly
PapyrusDotNet.PapyrusAssembly - Reading and Writing Papyrus Assemblies.

The Third-Party library: Mono.Cecil - Still the same purpose of course, Reading and Writing CLR Assemblies.


I will keep the wiki updated with any news. 
Cheerios!