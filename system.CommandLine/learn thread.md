# C# System.CommandLine Learn Thread

- Tutorial source: [Microsoft System.CommandLine](https://learn.microsoft.com/en-us/dotnet/standard/commandline/get-started-tutorial)
- Learning reason: I had a writing project will have apart that should is a commandline program, so I need to learn it.

# Structure of System.CommandLine

The System.CommandLine (following omit to Sys.CMDL) is a lib for eazier to build [POSIX](https://en.wikipedia.org/wiki/POSIX) command line application on windows(or other platform).

## Command Syntax

A input of command will be parsed to Tokens split by every space, and the Tokens will parse again to Commands, Arguments and Options.  
And if have a entire string enclosed in `"`, that will be process as a Token.

> ![CommandLineStructure](./Image/CommandLineStructure-1.png)

## Commands

Commands is the base of System.CommandLine lib, the everything of lib build on, include Sub-Commands, Arguments, Options, Parsers, etc.

> ![CommandLineStructure](./Image/CommandLineStructure.png)

### Root Commands

Every command-line application necessarily have root command, that mean the application itself. And it also mean the root of every Commands, Arguments, and Options, every things rely on.

The root command also is a kind of Command, but it haven't name that other commands have.

>~~This is a Consturct Area, Will be pasted a image in future.~~

>~~This is a Consturct Area, Will be pasted a image in future.~~

### Sub Commands



## Arguments

## Options

## Parser

## Action

## Validator

##
