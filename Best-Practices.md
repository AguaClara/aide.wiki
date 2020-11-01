* NO CROSS-DOCUMENT TESTS: When changing other features that are in their own document, write tests in that document. For instance, say I want superDerive to have some cool new behavior. My first step would be to make a test for it IN the superDerive document. Then I change the feature until I get the test cases I made for it actually passing. If they don't, and I learn through this exercise that I don't like that strategy, I can go back to the last version easily. When I finally nail down the behavior I want and get the tests passing, only then do I make a well-named version.
* SMALLER DOCS ARE FASTER: While working on pipeline, commits started taking forever, seriously slowing down development. This was VERY frustrating, so I am currently working to break it up into several documents, each having their own tests.
* DOCUMENT EXPORTED FUNCTIONS: If a function is exported, it needs good documentation. No excuses! Looking back at code I wrote a year+ ago, it is clear that the well-named and documented functions are by far the easiest to understand.

*Never replicate code or parts. Always link to the original. If the same type of component is needed multiple times (a tank for example) then create a design of a tank that can be used over and over again.
*Use robust geometry identifiers (when you select one thing and change the configuration, keep the identifier the same)

* If someone is working on something in a particular feature (some aspect of the plant), then start your own branch from the latest version and merge it in at the end. 
* This works better if you put a branch on one feature (i.e. LFOM in its own file rather than LFOM in a file with the rest of the plant). 
* Your improvement should be focused on one component (i.e. start with a working version of the LFOM then make changes on the branch, and invite others doing the same work to make changes. Then when it is working, merge it back in),
## units
Don't strip the units from numbers unless it is imperative. In that case make sure that the units were what you were expecting before removing them. Onshape does all of its calculations in MKS and thus there is no need to specify unit conversions or simplify units like there is in pint.
Don't attach units randomly. There shouldn't be any need to attach units to variables.
## Imports
* All external imports should be `export import`ed in [here](https://cad.onshape.com/documents/ea1c0fef91272adff0cc4b41/w/65efb40b6df7b9206b2a10b5/e/35555241b5dd1c028e6eaa79) so that when we change the version of an external library we are depending on, we only need to change the import in our code base once, rather than in every module.
* Standard imports should go in the standard imports module.
* current the standard library should not be included in our core imports because it was causing Onshape to not display any code popups or autocompletion.


How do you decide when to break a component into a separate file?
* This is up to us to weigh performance costs vs ease of use. For example, it can be really frustrating to have documents for every minor aspect of the plant (pipe tee vs pipe coupling, etc). That would have its own cost of being slow to reference so many different documents. 
* Good rule of thumb: “you’ll know when it is too heavy because your performance will slow”. That is the guiding principle for when to move it out.
* A part shouldn't have more than 20 features - instead, reference part studios for subcomponents.
* A part studio is something you “can keep in your head”

