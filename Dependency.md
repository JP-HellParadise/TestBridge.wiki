### If you want to add dependency, please follow this:

#### The dependency format is as follows: `curse.maven:<descriptor>-<projectid>:<fileids>`

1. `curse.maven` -> Required. Marks the dependency to be resolved by the curse maven website.
2. `<descriptor>` -> Can be anything you want. This file downloaded will have this in it's name, so it's good to use this to show which files are what. A good practice would be to have this as the project slug.
3. `<projectid>` -> The project id of the file you want to add as a dependency.
4. `<fileids>` -> The file ids of the file you want to add as a dependency, plus the any optional classifiers.

For more infomation please take look at [this](https://cursemaven.com/)
