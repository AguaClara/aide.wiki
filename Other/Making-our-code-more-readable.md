*Originally from a discussion by @ethan92429 in the aide_integration team.*

# Post

Hey @AguaClara/aide_integration 

Oliver shared a [wonderful presentation about code readability.](https://www.youtube.com/watch?v=56mETnrByBM). Having readable code is especially important because we're a student team with inherently high turnover and relatively low knowledge base. In an effort to make our current code bases more maintainable, I propose three initial improvements to be accomplished in the summer in this order:

1. Versioning and deploying our code to PyPi
2. Starting round-robin code reviews referencing the [PEP 8 Style Guide](https://www.python.org/dev/peps/pep-0008/) whenever pull requests are made
3. ALWAYS using python environments
4. TDD - always write tests first.

I will elaborate on these below:

## Versioning and deploying our code to PyPi

So far, things have been pretty ugly - we're working off of different branches than master. This means we need the following for each repo we'll be using. We should be using aide_render as a guide on how to do this:

| repo | version up with the latest (and passing tests) | on Pipy and Travis auto deploy/build |
|-------|--------------------------|-----------------------|
| aide_gui | | |
| aide_render | x | x |
| aide_draw| | |
| aide_design| | |
| aide_document| | |

@oliver-leung @Anishka99 I think all you'll have to do is [copy this.](https://github.com/AguaClara/aide_render/blob/master/.travis.yml) (changing a couple things, like the pypi password using the travis command line tool). I already turned on Travis for all of the aide_repos. But wait on this task until tomorrow- I have to change this to conda.

## Round-robin code reviews

In the Textbook world, I set up a rule on the master branch so that commits are only accepted once someone reviews the code. We could do the same on all of our master branches! Let me know if you have any reason not to do this.

## ALWAYS using python environments

We just have to be vigilant here and make sure instructions on using conda environments are available... [which they are](https://conda.io/docs/user-guide/tasks/manage-environments.html)

## TDD - always write tests first.

For Fusion, this is a tad more difficult because standard automated testing doesn't work. Therefore we have to explain how to perform a small collection of "smoke tests" that can verify our code base hasn't regressed. @oliver-leung @Anishka99 this is something we should be implementing ASAP. I recommend a video that shows expected performance. Use Adobe Screencasts to take it. Then include it in a testing section on the readme - maybe with a couple lines of the key ways to perform the smoke test.

# Comments

@oliver-leung @Anishka99 to set the PyPi password and username, set them as environmental variables in Travis like this: (under settings)
<img width="1094" alt="screen shot 2018-07-11 at 11 21 44" src="https://user-images.githubusercontent.com/8585379/42582327-d00368ee-84fc-11e8-8a58-47fef651f660.png">
You'll have to do this for each repo because there is no shared context, as stated [here.](https://github.com/travis-ci/travis-ci/issues/2069) So you'll also have to change the /travis to be just like the one I just uploaded for aide_render: 
<img width="294" alt="screen shot 2018-07-11 at 11 25 48" src="https://user-images.githubusercontent.com/8585379/42582456-2faf9420-84fd-11e8-93b5-24343eff1641.png">

---

@AguaClara/aide_integration I see your builds are failing... My fault!! Should be PYPI_PASSWORD and PYPI_USERNAME instead of with a $

---

As in, within the settings don't use a $, and within .travis.yml, DO use a $