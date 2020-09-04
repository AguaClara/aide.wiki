Always use simple imports to use other code. Don't do export import or newname::import to create new namespaces.

If the “thing” doesn’t change as very often, then it should be pulled out into its own document. Things that do change often should stay in the large doc. This matches typical project development.

Never replicate code or parts. Always link to the original. If the same type of component is needed multiple times (a tank for example) then create a 3 level design of a tank that can be used over and over again.

If we have separate documents, we can better enforce variable naming schema that will change less often. If they do change, then can also easily find exactly where that changed.

Use robust geometry identifiers (when you select one thing and change the configuration, keep the identifier the same)

* If someone is working on something in a particular feature (some aspect of the plant), then start your own branch from the latest version and merge it in at the end. This is ideal but not sure how well that will work. 
* This works better if you put a branch on one feature (i.e. LFOM in its own file rather than LFOM in a file with the rest of the plant). 
* Your improvement should be focused on one component (i.e. start with a working version of the LFOM then make changes on the branch, and invite others doing the same work to make changes. Then when it is working, merge it back in),

How do you decide when to break a component into a separate file?
* This is up to us to weigh performance costs vs ease of use. For example, it can be really frustrating to have documents for every minor aspect of the plant (pipe tee vs pipe coupling, etc). That would have its own cost of being slow to reference so many different documents. 
* Good rule of thumb: “you’ll know when it is too heavy because your performance will slow”. That is the guiding principle for when to move it out.
* A part shouldn't have more than 20 features - instead, reference part studios for subcomponents.
* A part studio is something you “can keep in your head”

