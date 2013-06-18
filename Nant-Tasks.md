Added by Rodrigo B. de Oliveira

##  \<booc\>

Compiles boo programs.
### Parameters
<table>
<tr><td> target </td><td> Output type, one of **library**, **exe**, **winexe.** Optional. Default: <b> exe</b>.</td></tr>
<tr><td> output </td><td> The output assembly. <b>Required</b>. </td></tr>
<tr><td> pipeline </td><td> AssemblyQualifiedName for the CompilerPipeline type to use. Optional. </td></tr>
<tr><td> tracelevel </td><td> Enables compiler tracing, useful for debugging the compiler, one of: Off, Error, Warning, Info, Verbose. Optional. Default: <b>Off</b>. </td></tr>
</table>
### Nested elements
* \<sources>: source files.   **<<<--- CAN'T FIND THESE 3**
* \<references>: assembly references.
* \<resources>: embedded resources.

### Examples
**Compiling a library**
```
<booc target="library"
         output="build/StyleChecker.dll">
   <sources basedir=".">
      <includes name="StyleChecker.boo" />
   </sources>
</booc>
```
**Using a different pipeline**
```
<booc target="exe"
         output="build/Example.exe"
         pipeline="StyleChecker.StyleCheckerPipeline, StyleChecker">
   <sources basedir=".">
      <includes name="Example.boo" />
   </sources>
</booc>
```
**Tracing**
```
<booc
         target="exe"
         output="build/booi.exe"
         tracelevel="Verbose"
         verbose="true">
   <sources basedir="src/booi">
      <include name="*.boo" />
   </sources>
</booc>
```
## \<boo\>
Runs embedded boo programs.
### Parameters
None.
### Nested elements
None.