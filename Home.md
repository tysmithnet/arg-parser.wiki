# ArgParser
Flexible argument parsing library and help screen generator
![demo](https://i.imgur.com/NgWFpfS.gif "Mock program example")

### Why?
Most existing libraries in this space do so using attributes and reflection. I find this approach to be restrictive and not conducive to extension. Extension is important because there a seemingly infinite amount of styles for how args should be interpretted.
 - switch style
   - `-h`, `--help`, `/?`, `-help`, `--value=something`, `value:something`
 - groupable parameters
   - `git commit -am something`
 - sub commands
   - `dotnet new`
 - count switches
   - `-vvv`

### Goal
> Provide a framework that allows for the creation of any type of argument parser, and a set of extensions that allow the user to opt into common styles.

It needs to be fairly trivial to create parsers for some of the most commonly used commands: git, find, dotnet along with similar help generation.

### Install + Start Hacking
    Install-Package ArgParser -Version 1.0.0-rc3
    dotnet add package ArgParser --version 1.0.0-rc3
    paket add ArgParser --version 1.0.0-rc3

[Setup your context](https://github.com/tysmithnet/arg-parser/blob/master/ArgParser/ArgParser.Testing.Common/DefaultBuilder.cs)

[Parse some args](https://github.com/tysmithnet/arg-parser/blob/master/ArgParser/ArgParser.TestApp/Program.cs)