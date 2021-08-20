# ASJS - An AssemblyScript Library for JavaScript
ASJS is a library for javascript to load and process AssemblyScript (as wasm). ASJS also includes utility scripts to compile itself, compile and format a project, auto process AssemblyScript exports and types, as well as a utility AssemblyScript.

## JS Library
The JavaScript library is the core feature of ASJS. The library introduces type processing to pull complex types from memory. AssemblyScript has a small loader that can do simple things but you have to do a lot of the work yourself. ASJS attempts to provide a simple and intuitive library for developers to process types between AssemblyScript and JavaScript. 

## ASJS Tools
tools.js is a collection of utilities for creating projects using ASJS as well as ASJS development.

## AssemblyScript Exports
ASJS can also process AssemblyScript exports via a typescript parser, it will then output a js file containing code for auto processing export types. That way you don't have to manually define all the export argument and return types. Just require the file and pass types to the exports.

## AssemblyScript Utility
ASJS also contains an AssemblyScript utility. It will help your format complex objects for better output to JavaScript.