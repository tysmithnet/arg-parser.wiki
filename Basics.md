# Basic Concepts
- This project is used to turn a string array into a populated option instance
- Options can be hierarchical in nature as can parsers
- Options are populated by parameters, and come in 2 fundamental shapes
  - parameters with identifiers: Switch
  - parameters without identifier: Positional
- In this framework, I define Switches to be identified by either a letter or a word e.g. `-h` or `--help`
  - You must specify a letter, word, or both to constitute a switch
- Positionals derive their meaning from their relative order

# Glossary
|Term|Definition|
|----|----------|
|Alias|Parsers require unique ids, but aliases allow parsers to share a token|
|Args|String array like what would be passed to `void Main(string[] args)`|
|Consumer|Something capable of turning a subset of args into something useful|
|Context|Args are parsed within a context which knows about all the capabilities and resources for parsing args in a certain way|
|Instance|Args are parsed into a populated instance|
|Iteration Info|As args are parsed, the read head moves to the end of the args, and Iteration Info is responsible for knowing the current state of the parse|
|Parameter|Individual unit of consumption and building block of Parsers|
|Parser|An aggregate consumer capable of consuming args and creating instances|
|Positional|A parameter whose purpose is signaled by its relative position in the args|
|Style|A collection of constructs and patterns that gives a certain kind of user experience for argument parsing|
|Switch|A parameter that has a textual identifier to singal that a parameter is being considered|
|Theme|This applies only to help text generation and contains information on how to format the help text|