This style guide outlines the coding conventions of the JotTouch SDK team. This document will continue to evolve, but at least this is a start.

# Apple's Coding Guidelines
Apple has already provided [Coding Guidelines for Cocoa](https://developer.apple.com/library/mac/documentation/Cocoa/Conceptual/CodingGuidelines/CodingGuidelines.html) and the JotTouch SDK team has adopted these guidelines with the following additions and exceptions.

# Exceptions
None so far!

# Additions
## Braces for All Conditionals

Braces shall be used on all conditionals, even if they are contained to one line.
### Example
This is good
```objective-c
if(something) { return 1; }
```
This is bad
```objective-c
if(something) return 1;
```
## Opening Braces on the Next Line for Methods
Opening braces for methods should follow the Xcode preference of having it on the next line.
### Example
This is good
```objective-c
- (void)doSomething 
{
```
This is bad
```objective-c
- (void)doSomething {
```
## Opening Braces On the Same Line for Conditionals/Loops/etc
### Example
This is good
```objective-c
if (followingStandards) {
   [self doItRight];
} else {
   [self getLaughedAt];
}
```
This is bad
```objective-c
if (followingStandards)
{
   [self doItRight];
} 
else
{
   [self getLaughedAt];
}
```
##Property Declarations
Property declarations shall only use modifiers if they differ from the defaults. The defaults for a property are (strong, atomic, readwrite).

### Example
This is good
```objective-c
@property (copy, nonatomic) NSString *myString;
```
This is also good
```objective-c
@property NSArray *myArray;
```
This is bad
```objective-c
@property (strong, readwrite) NSArray *myArray;
```