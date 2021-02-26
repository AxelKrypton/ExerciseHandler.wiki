1. <a href="#setup">The setup</a>
1. <a href="#mainOptions">The main options</a>
1. <a href="#compilationError">What to do if the compilation fails?</a>
1. <a href="#behindScene">What is going on behind the scene?</a>

***


The `Exercise Handler` is a `bash` script which takes care of all operations required to typeset LaTeX documents related to a lecture's tutorial.
Once set it up correctly, the user needs only to write exercises and solutions and the remaining tasks can be accomplished invoking the script using its command line options.
This already suggests to use an alias like
```bash
alias ExerciseHandler='/global/path/to/ExerciseHandler.bash'
```
## Important remarks:

Never change the folder structure or rename files created in the setup phase.
This would break most of the functionality, leading to undesired situations.
Please, avoid also to rename exercise and/or solution files.
This would break some functionality and potentially lead to some unexpected behaviour of the code.
Renaming an exercise file before having used it in a final sheet should be harmless, though (on constraint that the solution file is renamed in the same way).
If you, instead, really need to rename a file that has been used in a final sheet, consider to remove and produce again such a final sheet (after having renamed the exercise **and** the solution file in the same way).

A related remark concerns the usage of Version Control Systems in your `lecture folder` and how to ensure that the `Exercise Handler` properly works on any clone of such folder. You need to make sure that the auxiliary hidden files `.exercises.log` and `.exam.log`, respectively in the `FinalExerciseSheets` and `FinalExams` subfolders, are tracked. To cope with errors due to an incomplete folder structure in some clone of your `lecture folder` it will be, instead, sufficient to run the setup also there, so you will not need to track folders as long as they stay empty.

<a name="setup" />

## The setup

Once cloned the repository somewhere, go to your probably empty lecture folder and run the setup via something like `ExerciseHandler -U`.
Many folders and some files will be created.

|    :file_folder: or :page_facing_up:   | Description |
|    :-------------------------------:   |     ---     |
|       **`Exercises`**                  | Pool of all exercises of the lecture. |
|       **`Figures`**                    | Any figure of any pdf shall be put here. |
|       **`FinalExams`**                 | This folder contains the final exams and their solutions. |
|       **`FinalExerciseSheets`**        | Handed out exercise sheets. |
|       **`FinalSolutionSheets`**        | Finalized solutions of the exercise sheets. |
|       **`PresenceSheets`**             | Folder for automatically produced presence sheets. |
|       **`Solutions`**                  | Pool of solutions of exercises. |
|       `TexLocaldefs.tex`               | File to provide lecture specific information. |
|       `ThemeInUse.tex`                 | Theme to typeset documents. |
|       **`tmp`**                        | Temporary files folder, a sort of trash. |

Afterwards, open the `TexLocaldefs.tex` file and fill it out.
Most of information shall be put in the `%__DEFINITIONS__%` block and it will be used to compose the header of the documents.
Read [here](How-it-works#behindScene) for more information about the `%__XXX__%` blocks.

:warning: &nbsp; Never edit or delete such blocks :heavy_exclamation_mark:

Possible languages to be passed to the `babel` package in the `\PassOptionsToPackage{language}{babel}` line are
* `british` :uk: &nbsp;&nbsp; `american` :us: &nbsp;&nbsp; or more generally `english` 
* `german` :de:
* `french` :fr:
* `italian` :it:

:warning: &nbsp; If you use :uk: or :us:, be sure to have at least version 1.7a of package `translations`.

<a name="mainOptions" />

## The main options

As already described in the [README](https://gitlab.itp.uni-frankfurt.de/lattice-qcd/ag-philipsen/ExerciseHandler/-/tree/master), the `Exercise Handler` behaviour is changed using command line options and running it with the `-h` one gives access to the helper.
To give an idea about the main functionality let us describe here in the following the main use cases.

### Producing new exercises

The `-N` option should be used whenever a new exercise has to be created.
If the name of the new file (with or without `.tex` extension) is not provided on the command line, it will be interactively asked to the user.
Then a new *empty* exercise file and a new corresponding *empty* solution file are created in the **Exercises** and **Solutions** folders, respectively.

Here, *empty* does not mean completely blank.
The new exercise and solution files contain four `%__XXX__%` blocks, whose meaning will be discussed [later](How-it-works#behindScene).

:warning: &nbsp; Never edit or delete such blocks :heavy_exclamation_mark:

In the `%__BODY__%` block, either the `exercise` or the `solution` LaTeX environment is contained.
It is here where the user should add the exercise or solution text.
Optional arguments can be passed to these environments.
A first optional argument is a string which plays the role of a subtitle, while a second optional argument may be used to assign a score to the exercise (as pure number).
Try to use them and check out how they are typeset in the pdf.

<sub>**Note:** The second optional parameter of the `solution` environment is available in versions `> 1.0`. </sub>

### Typeset a sheet

The options `-E`, `-S` and `-X` produce an exercise sheet, a solution sheet and an exam, respectively.
Unless the `-f` secondary option is specified, the sheet is produced and opened, but it is stored in the **tmp** folder.
This should be the way to have a look to what has been produced up to a certain point in the sheet typesetting.
When the sheet is considered final, run again the `Exercise Handler` adding the `-f` option and you will then finalise your sheet, saving it in the corresponding folder.
From this point on, modifications to it should be done using the `-x` and `-n` options.

Remember that, without using the `-n` option, a new exercise/exam sheet will have the first availabe number after those already finalized, while a new solution sheet will refer to the last produced exercise sheet.

### Make a presence sheet

After having provided the names of the students one per line in the `students` file included in the **`PresenceSheets`** folder, the `-P` option produces a table to be used to register the presence of students in a tutorial.
This functionality could be used alone and the `Exercise Handler` could be a tool to produce the presence sheets during the semester by a tutor whose only task is to give a tutorial.

The commands `\hideSignatureColumnInPresenceSheet` and `\hideExercisesColumnInPresenceSheet` in the `TexLocaldefs.tex` file can be used to customise the presence sheet appearance.

The column with the exercise is thought as a way to keep track of the students score or to make the students self-evaluate.

### Exporting the own work and inheriting past work

Despite version `1.0` of the `Exercise Handler` provides the user with a very large and useful set of functionality, it was not possible to automatically pass on the material produced or reuse/continue past work.
From versions `>1.0` the options `-T` and `-I` are exactly thought to deal with these two tasks.  
Using `-T`, the own work is exported in two tarballs; one containing only the final sheets as `pdf` and one containing all the files needed to continue or reuse the material in the future.
Using `-I`, it is possible to inherit past work and setup the "tutorial environment".
Note that the option `-I` needs a tarball that has to have been previously created via the `-T` option.

Please, remark that passing on your work as hand-made tarball is also possible but anyway discouraged, since it requires more knowledge and possibly work for the heir.


<a name="compilationError" />

## What to do if the compilation fails?

It can happen that errors occur during the LaTeX compilation.
In this case you will get an error with already some instructions by the `Exercise Handler`.
In this case, all the LaTeX files are left in a temporary folder in the **`tmp`** folder, which can be used to investigate the problem.
You can have a look to the `.log` file or simply modify the LaTeX files in this folder and try to interactively compile the main LaTeX file.

If you loaded packages in different exercises and/or in the `TexLocaldefs.tex` file, consider potential conflicts arising from them.
Continue reading the following section to have more information about this point.


<a name="behindScene" />

## What is going on behind the scene?

For the common user, it should not be important to know in detail how the `Exercise Handler` has been implemented.
However, it is worth having an idea of what happens when the script is invoked.
For simplicity, let us focus on the `-E` option, which is used to produce an exercise sheet.

Thinking to the structure of a generic LaTeX file, it should be common to split it in preamble (whatever preceeds the `document` environment) and body (the `document` environment).
The preamble, then, is made of a bunch of `\usepackage` commands together with some (optional) definitions, e.g. new macros or commands declarations.
Therefore, three blocks (packages, definitions and body) can be unambiguously identified.

Imagining, now, to establish, given an exercise sheet, which LaTeX code is necessary to typeset each single exercise, it should be intuitive that all of them will potentially contribute to each of the blocks previously defined.
This is the idea behind the main design decision of the `Exercise Handler`.
**To guard each block in order to be able to build a LaTeX file out from several ones, following an easy-to-automatise procedure**.
This is the reason why an *empty* exercise looks like this
```latex
%__BEGIN_OPTIONS__%

%__END_OPTIONS__%


%__BEGIN_PACKAGES__%

%__END_PACKAGES__%


%__BEGIN_DEFINITIONS__%

%__END_DEFINITIONS__%


%__BEGIN_BODY__%
\begin{exercise}

\end{exercise}
%__END_BODY__%
```
and why the `%__XXX__%` blocks should **never** be edited or deleted.

The attentive Reader will have remarked that also a `%__OPTIONS__%` block is present and we did not mention it so far.
In order to understand what it is needed for, we should say something about the *LaTeX theme* which is internally used by the `Exercise Handler`
All the main LaTeX files are produced and compiled internally from within the `bash` script.
Doing so would be, in principle, enough to get a final pdf, but it would also mean to impose a given layout, which could be changed only deepening into the `bash` code.
Said differently, we would probably upset those user who, knowing LaTeX but not `bash`, would feel hindered from implementing any change to the pdf layout.
Moreover, if a change of the layout implied a change of the `bash` code, it would be impossible to have different layouts in a neat way.
Therefore, we decided to associate a *LaTeX theme* to the lecture, which contains all the LaTeX commands used in the documents production.
In this way, extensive customisations are possible, having *only* to respect the commands signature ([here](The-LaTeX-theme) you can find a detailed description).
When the [setup](How-it-works#setup) of the script is run, the theme is copied to the lecture folder.
The user can provide her/his own theme using the `-t` option, but if none is specified a default one provided together with the `Exercise Handler` is used.
It is of course possible to use the default theme as starting point for later modifications.

Now, as it can be easily imagined, a theme will contain some LaTeX definitions, which in turn could need some packages to be loaded.
The user, unaware of which packages are loaded in the theme, could load the same package in the `TexLocaldefs.tex` file.
Loading twice the same package using the `\usepackage` command is not a problem, but loading the same package *more than once* with *different options* **is** a problem.
And exactly to avoid option clashes the `%__OPTIONS__%` block was introduced.
In it the `\PassOptionsToPackage{option}{package}` should be used to pass options to packages which are loaded in the `%__PACKAGES__%` blocks.

### Package conflicts and package order

Despite the `%__OPTIONS__%` blocks may help to avoid package options clashes, errors due to the way the packages are loaded could still occur.
And, unfortunately, it is not so uncommon.
The package `hyperref`, just to mention one, is by far the one causing most conflicts (refer to section 9 of [its manual](https://ctan.space-pro.be/tex-archive/macros/latex/contrib/hyperref/doc/hyperref-doc.pdf) for an almost complete list).
Now, considering that each exercise could, in principle, include some packages, it may happen that typesetting an exercise sheet with the same exercises in a different order may break down the compilation.
This is a severe, hard-to-fix problem, of which we are perfectly aware.
We speculated a bit about how to automatically check a list of packages, but we are pretty sure that a stable, long-term solution does not exist, just because new package with new conflicts could be released in the future.
Therefore, for the moment, we leave up to the user the responsibility to ensure a correct packages loading.
Keep in mind that the packages loaded in the `%__PACKAGES__%` blocks are collected in the following file order.
1. `ThemeInUse.tex`
1. `TexLocaldefs.tex`
1. Exercises or solutions files

On the other hand, it is hard to imagine that, to prepare exercises and solutions for a lecture, many fancy packages are required in different files.
However, if a conflict occurs, you have always the maybe not ideal solution to move the involved packages to the `TexLocaldefs.tex` file, in the correct order.

We are still considering to implement some optional automatic reordering of the packages, but we are not yet fully convinced that it is a sensible thing to do.
The main worry comes from the fact that some third party change in future could invalidate some of our reordering, making the `Exercise Handler` potentially break the user code.
And in such a case the user should change the `bash` code in order to fix the situation.


#### Reading the code

In case you wish or need to deepen into the implementation, we are confident enough to say that it should not be hard to read the `bash` code.
Start with the `ExerciseHandler.bash` file and then refer to `ProduceSheet.bash`.
At this point you should have an overview of what happens underneath and you could start to have a look to what single `bash` functions do.
