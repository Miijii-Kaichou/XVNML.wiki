\*\*\*DISCLAIMER: AS OF THE TIME OF THE CREATION OF THIS PAGE, ALL LINKS TO THE CLASSES ARE NO FUNCTIONAL AT THIS TIME. PLEASE KEEP AN EYE OUT WHEN LINKED ARE CREATED FOR THESE.\*\*\*

This section will be fully dedicated to the difference classes and methods that you are able to use with the XVNML SCLA. This section is helpful if some of the previous sections need more explanation or transparency, so that way you're able to use everything that the SCLA has to offer as a developer. Anything that hasn't been fully explained for example: the Dialogue Writer and CPDs, can be greatly detailed here.

Refer to this documentation if you are ever stuck anywhere, or you don't understand some of the functions, methods, fields, properties, and classes that you may come across when using the SCLA.

***

# 10.1 XVNML.Core Namespace #
This namespace contains all the core features needed to power the low-level end of the XVNML SCLA. Having a good understanding of this namespace will grant you the ability to create your own Macro Libraries, as well as create you own Utilities that XVNML hasn't provided yet.

## 10.1.1 XVNML.Core.Dialogue ##
DialogueScript<br>
DialogueWriterProcessor<br>
SkriptrLine

## 10.1.2 XVNML.Core.Extensions ##
Extensions<br>
ListExtensions

## 10.1.3 XVNML.Core.Macros ##
DefiniedMacrosCollection<br>
InvalidMacroException<br>
MacroArg<br>
MacroInvoker<br>
MacroNotImplementedException

## 10.1.4 XVNML.Core.Native ##
NativeInvocationAttribute
RuntimeReferenceTable

## 10.1.5 XVNML.Core.Parser ##
SkriptrParser<br>
TagParser

## 10.1.6 XVNML.Core.Tags ##
AssociatedWithTagAttribute<br>
DefinedTagsCollection<br>
TagBase<br>
TagConfiguration<br>
TagEvaluationState<br>
TagParameterInfo<br>
TagResolver

## 10.1.7 XVNML.Core.Tokenizer ##
SyntaxToken<br>
Tokenizer

***

# 10.2 XVNML.Input Namespace #
This namespace simply contains the InputEvent enumerator, as well as the VirtualKey enumerator, showing you some of the valid input with regard to XVNML, as well as to your target device.
InputEvent<br>
VirtualKey

***

# 10.3 XVNML.Utilities Namespace #
This namespace contains all the tools you need to be able to create custom tags, macros, as well as Macro Libraries. This will also get into more detail on what the Dialogue Writer is, its properties, and its methods/functions. 

## 10.3.1 XVNML.Utilities.Object ##
XVNMLObj

## 10.3.2 XVNML.Utilities.Diagnostics ##
XVNMLLogger<br>
XVNMLLogLevel<br>
XVNMLLogMessage

## 10.3.3 XVNML.Utilities.Dialogue ##
DialogueWriter

## 10.3.4 XVNML.Utilities.Macros ##
MacroAttribute<br>
MacroCallInfo<br>
MacroLibraryAttribute

## 10.3.5 XVNML.Utilities.Tags ##
Arg<br>
Audio<br>
AudioDefinition<br>
Author<br>
Cast<br>
CastDefinitions<br>
Copyright<br>
Date<br>
Dependency<br>
DependencyDefinitions<br>
Description<br>
Dialogue<br>
DialogueGroup<br>
Image<br>
ImageDefinitions<br>
Keycode<br>
KeycodeDefinitions<br>
Macro<br>
MacroCache<br>
Metadata<br>
Portrait<br>
PortraitDefinitions<br>
Proxy<br>
Scene<br>
SceneDefinitions<br>
Source<br>
Tag<br>
Tags<br>
Title<br>
Url<br>
UserDefined<br>
Voice