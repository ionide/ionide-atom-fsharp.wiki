# Current Feature Enhancements

## General
- [ ] Local overloads for all settings in `.ionide` file

## Autocomplete 
- [ ] Add F# keywords [#141](https://github.com/ionide/ionide-fsharp/issues/141)
- [ ] Use text buffer for completions 
- [ ] Multiple Completion Providers [#195](https://github.com/ionide/ionide-fsharp/issues/195)
- [ ] Path completion in strings and comments
- [ ] Use xml doc files for tooltips


## Ionide-FAKE

- [ ] Improve Error Messages [#203](https://github.com/ionide/ionide-fsharp/issues/203)


## FSI Panel

_[FSI panel enhancements discussion](https://github.com/ionide/ionide-fsharp/issues/104)_

- [ ] Code Input with autocomplete
- [ ] Support commandline args for fsi (default launch)
- [ ] Launch FSI with configs (sets of commandline args)

# Code Snippets

Compiler Safe Snippet style that can be translated to the appropriate format for atom, vscode and vs?

- [ ] Computation Expression Builder
- [ ] Type Definition, abstract types, structs, interfaces
- [ ] Members, member vals, abstract members
- [ ] records
- [ ] match cases
- [ ] `.ionide` settings snippets (default config etc)



# New Features

_New features that already exist in VFPT will likely depend on the completion of [the revamp of VFPT.Core](https://github.com/fsprojects/VisualFSharpPowerTools/issues/1318)_

## Editor Pane Enhancements 

- [ ] [Code Folding/Outlining VFPT style](http://fsprojects.github.io/VisualFSharpPowerTools/outlining.html)
- [ ] [Syntax Coloring](http://fsprojects.github.io/VisualFSharpPowerTools/syntaxcoloring.html)
- [ ] AST Based Document Map/Outline [#76](https://github.com/ionide/ionide-fsharp/issues/76)
- [ ] Function Argument Helper (tupled and curried) [#69](https://github.com/ionide/ionide-fsharp/issues/69)
- [ ] Brace matching for appropriate F# constructs

### Using [Block Decorations](http://blog.atom.io/2016/02/03/introducing-block-decorations.html) 

- [ ] Source Peek via SorceLink
- [ ] [Definition Peek](http://fsprojects.github.io/VisualFSharpPowerTools/peekdefinition.html)


## Editor Control Enhancements

- [ ] [Goto Definition/Source in code or via web with SourceLink](http://fsprojects.github.io/VisualFSharpPowerTools/navigatetosource.html)
- [ ] [Rename Refactoring](http://fsprojects.github.io/VisualFSharpPowerTools/rename.html)

## Code Generation

- [ ] [XmlDoc Stub Generation](http://fsprojects.github.io/VisualFSharpPowerTools/xmldoc.html)
- [ ] [Union Pattern Case Generation](http://fsprojects.github.io/VisualFSharpPowerTools/unionpatternmatchcasegeneration.html)
- [ ] [Record Stub Generation](http://fsprojects.github.io/VisualFSharpPowerTools/recordstubgeneration.html)

## Project System Enhancements

- [ ] [Generate References for F# Interactive](http://fsprojects.github.io/VisualFSharpPowerTools/generatereferences.html)


- [ ] Proper Syntax Highlighting

## Code Info Panel
- [ ] Show full type signature with all methods and overloads with their documentation
- [ ] Include remarks and other documentation sections left out of tooltips


# Tool Integration

- [ ] FSharp.Formatting preview
- [ ] [Forge for project management](https://github.com/fsprojects/Forge)
- [ ] [BenchmarkDotNet](https://github.com/PerfDotNet/BenchmarkDotNet)
- [ ] Test Runners?


# Documentation
- [ ] Contribution Guide
- [ ] Templates for Github Issues
- [ ] Commands per package for vscode and atom
- [ ] More detailed getting started guide
- [ ] Troubleshooting FAQ
- [ ] Developer Blog
- [ ] Source code architecture and functionality docs
- [ ] Redo readmes for all packages

