# Learning FeatureScript from an Onshape Context

As the intersection of Onshape CAD and FeatureScript code has grown for the AIDE team, so has the necessity for greater understanding between the two frameworks. But while it's comparatively easier for programmers to learn to CAD, as it's more visually-oriented, learning to program in a less traditional environment such as Onshape can be understandably daunting.

The purpose of this guide is to help those who are experienced in the CAD side of Onshape efficiently gain a lean understanding of FeatureScript. It's not meant to be a full tutorial on every aspect of FeatureScript, nor is it meant to teach how to program Feature Types from the ground up. Rather, CAD-ers will be able to quickly learn just enough about FeatureScript for it to greatly augment their abilities in CAD and integrate it better with FeatureScript.

> FeatureScript is more precisely a part of the entire Onshape platform. From here on out, **Onshape** refers to the CAD-ing aspects of the Onshape platform that exists in Part Studios and Assemblies, and **FS** refers to FeatureScript code and Feature Types that exist in Feature Studios.

1. This guide is meant more of a supplement to official FS learning resources. I highly recommend that you continue your learning after this tutorial with the FeatureScript [guided tutorials](https://cad.onshape.com/FsDoc/tutorials/create-a-slot-feature.html) and [full documentation](https://cad.onshape.com/FsDoc/intro.html).
1. This guide is starting out with less detail and will be fleshed out with graphics in the future to be its own standalone document.

## Onshape Building Blocks

In Onshape, there are two main categories of building blocks that can interact with FS: **Features** and **configuration variables**.

### Features

If you've ever used an Onshape Part Studio (**PS**), you've likely added a Feature to that Part Studio. Onshape provides many built-in Feature Types, like Extrude and Fillet, that usually affect the geometry within a PS.

Each Feature in a Part Studio can be thought of as an instance of a Feature Type (**FT**). For example, a part studio with the Features "Extrude 1", "Extrude 2", and "Extrude 3" has three instances of the Extrude FT.

Features are the only way in which you can get FS to interact with Onshape. You can program custom FT's within a Feature Studio, and then import that FT into whatever PS you want to work with. FT's can do all of the functionality that you get with PS's, and then some.

### Configuration Variables

Sometimes, you want to maintain some abstract value to be used in your PS Features, like the height of a box. That's where configuration variables come in. You can add new variables that appear in the top left of the PS UI, and then edit them without affecting anyone else that's using the PS. Then, insert them into your Features with the `#` symbol.

A less commonly-used way of adding configuration variables is adding a Variable Feature. It works the similarly to traditional configuration variables, with a few twists:

1. The variable can't be called before the Feature is instantiated in the Feature list
1. Changing the variable affects anyone who looks at the PS

These two building blocks form the basis of how FS can be used to change Onshape CAD models - now, we'll see how we can interact with them from the FS side.

## FS Feature Type Building Blocks

The code that goes into FT's can seem very verbose at times. The FT declaration likes to throw things like `annotation` or `precondition` or `map` at you. Instead of focusing on the details, we'll instead go over the basics of how FT are programmed and configured.

To create a FT, go into a Feature Studio and click on "New feature" at the top. It's that simple. You can then change the "Feature Type Name" at the top, as well as the internal name (that defaults to `myFeature`). The user will only ever see the "Feature Type Name", though.

You may also notice the statement `function(context is Context, id is Id, definition is map)` at the top. Without getting into too much detail, FT's are essentially functions, each with the same three parameters:

- `context` is an abstract representation of the PS that you're instantiating the FT in.
- `id` is the unique identifier that this Feature instance has.
- `definition` is a "bin" of data that will store the inputs that the user passes into the Feature.

These parameters are given by the PS, so feel free to use them anywhere within the body of the FT.

### Parameters

Almost every FT has parameters in the PS UI that one can change. For example, an Extrude Feature can be set to be a subtracting extrude, and you can set how deep the extrude goes.

In order to add that to our custom FT, place your cursor in the `precondition` section, between the `{}`'s. This section defines the input fields that the user sees in the PS UI. Then, click on the Feature parameters dropdown menu at the top, labeled with a "p". Some of these parameter types are a bit complex, like `Query`, so let's go with a simple one: Length.

Like with the FT, you can change the name of this parameter in the `annotation`. You can also change the *key* that it's stored under in `definition` by changing whatever follows `definition.`, and then access it later on in the FT body.

### Running Calculations

Once the Feature has taken in parameters from the user, the body of the FT the runs functions and calculations in order to get something meaningful out of the inputs. How one goes about writing these functions is beyond the scope of this tutorial, though I will say that it's fairly easy to understand existing FS code through FS's Integrated Development Environment (**IDE**) functions. Simply hover over or Ctrl/Cmd-click on any function or variable that you're unfamiliar with, and the FS IDE will show you where it's defined or how it works.

### Configuring Variables

There are two different ways to make variables accessible from within a Part Studio, and they correspond to two different ways of organizing the FT with the PS.

#### Feature in Part Studio

Suppose that you have an existing Part Studio with geometry in it, and you want to bring in some variables or calculations that are in a custom Feature. In your custom FT, you can do this with one of two functions:

1. `setVariable(context, name, value)` sets an existing configuration variable or creates a new one with the provided `name` and `value`. Note that this does not create a new Feature within the PS, and is meant to interact with the configuration variables in the top left of the PS.
2. `assignVariable(context, id, definition)` creates a Configuration Variable Feature in the PS with a `name` and `value` provided in the `definition` map. Note how its parameters match the given parameters when you create a FT. This function is meant for cases where the variable doesn't already exist in the Part Studio.

#### Part Studio in Feature

One of the more amazing aspects of FS is the ability to import and interact with a PS directly in the code. Combined with Ethan's SuperDerive FT, you can SuperDerive (**SD**) another PS from inside of your custom FT. The way to do this is much more complex than the above `setVariable` or `assignVariable` functions.

```javascript
SD::superDerive(context, id, {
            "operationType" : NewBodyOperationType.NEW,
            "partStudio" : {
              buildFunction: LFOM::build,
              "configuration": definition,
              partQuery: qEverything(EntityType.BODY)
            } as PartStudioData,
            "location" : definition.location,
            "customConfiguration" : false,
            "mcName" : "",
            "includeVariables" : false,
            "suppressGeometry" : false
        });
```

Much of this is extraneous and difficult to understand, but if you're familiar with using SD in a PS, some of these inputs may seem familiar to you. For now, the most important thing to understand is the `"configuration": definition` line that adds your definition map to the configuration of the PS that's being SD-ed.

These two methods of tying together Features and Part Studios are used in tandem with the new 3-level design, which will be detailed in the future.