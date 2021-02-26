1. <a href="#backward-compatible">I pulled and I cannot compile any more old files. Why?</a>
1. <a href="#crossreference">How may I do cross-references to different exercises or solutions?</a>
1. <a href="#external-refs">How may I refer to labels in other final sheets?</a>
1. <a href="#cleveref-language">Why doesn't `cleveref` use the language set as option to `babel`?</a>
1. <a href="#fix-complex">How should I fix a final sheet removing or adding an exercise?</a>
1. <a href="#date-specification">Is there a way to automatically put dates in the sheet subtitle?</a>
1. <a href="#no-watermark">Is there a way to delete the watermark from exercise sheets?</a>
<!--
1. <a href="#"></a>
-->

***

Since it could be that the Wiki documentation leaves some questions open, we collected here a set of hopefully useful questions, intended to help in the usage of the `ExerciseHandler`.


<a name="backward-compatible" />

### I pulled and I cannot compile any more old files. Why?

Not all changes guarantee backward compatibility and the natural evolution of any software may require breaking changes.
We always try to limit them, but it is not always possible.
Here some information to help the user to stay up-to-date.

#### Between version 1.0 and following one

:boom: [**2e790fd**](https://gitlab.itp.uni-frankfurt.de/lattice-qcd/ag-philipsen/ExerciseHandler/-/commit/2e790fd05a6662ec10281915ec262e00e404970b) :boom: On `17.05.2018` the commands `\translate` and `\Translate` were renamed to `\EH@translate` and `\EH@Translate`, respectively.
This was done to avoid conflicts with the `translator` package, often loaded by common packages, like `siunitx`.
As side effect, all previous `LaTeX` code using the old version of these commands has been broken, but a simple replacement is enough to fix it.
```Tex
%Change \translate{...} to
\makeatletter
  \EH@translate{...}
\makeatother

%Change \Translate{...} to
\makeatletter
  \EH@Translate{...}
\makeatother
```
If you pulled after this change, you also need either to replace your `ThemeInUse.tex` file with the updated version, if you are using one of the distributed ones, or to rename the commands in your `ThemeInUse.tex` file, if you are using a customised theme.  



<a name="crossreference" />

### How may I do cross-references to different exercises or solutions?

`LaTeX` is very powerful and creating cross-references to new user-defined environments should be straightforward.
In particular, then, it is easy to refer to different exercises or solutions which appear in the **same** sheet.
A very basic way to do so is to create a label to the `exercise` or to the `solution` environment
```Tex
\begin{exercise}[Cool exercise][5] \label{exercise:cool}
    %Exercise text
\end{exercise}
```
and then use it in another `exercise` or `solution` environment as
```Tex
\begin{solution}[Cool solution]
    As it was remarked in exercise~\ref{exercise:cool}, % ...
    %More text
\end{exercise}
```
where the `\ref{exercise:cool}` will be substituted by the corresponding number.

Despite this already may satisfy most of the needs, `LaTeX` users often facilitate their life with references using external packages.
Probably the most used one is [`cleveref`](https://ctan.org/pkg/cleveref?lang=en), which provide a clever way to make cross references, mainly taking over the task of understanding what is being referenced.
For example, a reference to a section which could look like `section~\ref{sec:cool}` or even better as `\sectionname~\ref{sec:cool}`, could be replaced using `cleveref` by `\cref{sec:cool}` and it would lead to the same result in the document.
Of course, if dealing with user defined environments, `cleveref` cannot be so smart to know what the user implemented and wishes.
Nevertheless, it offers the commands `\crefname` and `\Crefname` to set new names to be used in cross references.
The second one is just a variation of the first, which is automatically used e.g. at the beginning of sentences.
Therefore, it is enough to add to the `%__DEFINITIONS__%` block of your `TexLocaldefs.tex` file, for example, the lines
```Tex
\crefname{Exercise}{exercise}{exercises} % 1st argument fixed (name of the counter), 
\Crefname{Exercise}{Exercise}{Exercises} % 2nd and 3rd are the sigular and plural 
\crefname{Solution}{solution}{solutions} % names to be used in the text by \cref 
\Crefname{Solution}{Solution}{Solutions} % and \Cref, respectively.
```
to be able to refer to exercises and solutions simply as `\cref{label-name}`.
The example above would become
```Tex
\begin{solution}[Cool solution]
    As it was remarked in \cref{exercise:cool}, % ...
    %More text
\end{exercise}
```

There is still an aspect that is not ideal.
If we change the language passed to `babel` we need to change also the new `\cref` commands and this could be annoying.
This can be avoided using the following code (guaranteed to work for versions `> 1.0`)
```Tex
\makeatletter
  \crefname{Exercise}{\EH@translate{exercise}}{\EH@translate{exercises}}
  \Crefname{Exercise}{\EH@Translate{exercise}}{\EH@Translate{exercises}}
  \crefname{Solution}{\EH@translate{solution}}{\EH@translate{solutions}}
  \Crefname{Solution}{\EH@Translate{solution}}{\EH@Translate{solutions}}
\makeatother
```
where the `\EH@translate` and `\EH@Translate` commands are part of the `Exercise Handler` code.

**Side remark:** `cleveref` should be loaded after `hyperref` and you could be worried about packages conflicts.
Indeed, to load and use `hyperref` is not a good idea for two reasons.
First, because it will probably not add so much to the typical work done during the semester and, second, because it is by far the most problematic package regarding compatibility with other packages.
Go [here](How-it-works#package-conflicts-and-package-order) to read more about it.



<a name="external-refs" />

### How may I refer to labels in other final sheets?

In `LaTeX` it is possible and definitely trivial to refer to labels created via the `\label` command in different source files.
It is sufficient to access the correct information in the `.aux` file of the external source and to use it properly.
Fortunately, the [`xr`](https://ctan.org/pkg/xr) packages does this for us and it provides a very handy command to be used in the preable to get access to labels of a different file.
After having loaded the package via `\usepackage{xr}` either in one exercise/solution or in the `TexLocaldefs.tex` file, you can add (guaranteed to work for versions `> 1.0`)
```Tex
\externaldocument[prefix]{externalFile}
```
to the `%__DEFINITIONS__%` block of the exercise/solution where you want to refer to the labels of the external file, in order to be ready to refer to them.
Here, the `prefix` is an optional prefix, which is useful if you have identical label names in different files.
If you give this optional parameter, then all the labels in the external file will have to be referred prepending the `prefix` to the label name in the `\ref` command.

Please, notice that it is highly encouraged to **use a global path** as `externalFile` in order to avoid problems due to what the `Exercise Handler` does underneath.

Probably an example might help to clarify the way to go in practice.
Imagine to have in one exercise of the final sheet number 3 an equation which has a label `\label{eq:cool}`.
We want to refer to it in the solution sheet.
Then in the file solution `tex` file we will have something like
```Tex
%__BEGIN_PACKAGES__%
\usepackage{xr}
%__END_PACKAGES__%


%__BEGIN_DEFINITIONS__%
\externaldocument[EX-]{/path/to/FinalExerciseSheets/ExerciseSheet_03/ExerciseSheet_03}
%__END_DEFINITIONS__%


%__BEGIN_BODY__%
\begin{solution}
    External reference to eq.~\ref{EX-eq:cool} or,
    even better, to \cref{EX-eq:cool} in the exercise.
\end{solution}
%__END_BODY__%
```
where the exernal file is given *without* extension.



<a name="cleveref-language" />

### Why doesn't `cleveref` use the language set as option to `babel`?

In principle, this is perfectly normal, because the package `cleveref` does not automatically detect what is going on around when it is loaded.
Moreover, writing `\PassOptionsToPackage{language}{babel}` in the `TexLocaldefs.tex` file just set the `language` as option for the `babel` package, nothing more.
To tell `cleveref` which language to use, it is enough to add `\PassOptionsToPackage{language}{cleveref}` to the `TexLocaldefs.tex` file in the `%__OPTIONS__%` block.

If you are wondering if there is a way to just set the language *globally* as you would have done passing the `language` to the `\documentclass` as optional parameter in a standard `LaTeX` document, the answer is yes, there is, but it is neither very straightforward to achieve nor really encouraged.
Despite the fact `LaTeX` provides the command `\PassOptionsToClass`, this will pass an option to the `documentclass` and it will not set a global option, i.e. an option passed to all packages.
An alternative could be to set directly the internal name with something like
```Tex
\makeatletter
    \def\@classoptionslist{language}
\makeatother
```
but this will hide possible `documentclass` options hard-coded in the `Exercise Handler` and, therefore, it is not encouraged.
There could be smarter ways to achieve the same, but a line like `\PassOptionsToPackage{language}{package}` for each package that need a language specification is definitely reasonable to have.



<a name="fix-complex" />

### How should I fix a final sheet removing or adding an exercise?

In our experience, this case is quite rare and we never had the need to add some automatic functionality to deal with it.
We recognise, though, that it might happen to have to remove or add an exercise to an already finalised sheet and, therefore, we would like to point out how to proceed.  
The basic idea is to remove by hand the finalised sheet (and the correspondent solution is existing) and to typeset it (or them) again.
Just go into the correct `Final[...]` folder(s) and remove the subfolder(s) containing your to-be-fixed sheet(s).
Then go back to the main folder and use the `ExerciseHandler` to produce them again (this time with the correct exercises in them).  
Note than, since using the option `-x` makes any specified exercise number be ignored, the same result cannot be achieved with the `-e` option.



<a name="date-specification" />

### Is there a way to automatically put dates in the sheet subtitle?

If you are looking for a functionality of the `Exercise Handler`, there is none.
But this is due to the fact that the powerful Linux command `date` can be used directly from the command line to specify the value of the `-p` option.
This means that, supposing to have `\def\exerciseSheetSubtitlePrefix{}` in the `TexLocaldefs.tex` file, writing
```Bash
-p "$(date -d "next Monday" +'%d.%m.%Y')"
```
on the command line will print `23.04.2018` in the `pdf` file (if given on the 19 April 2018, for example).

Maybe you are not a `bash` expert and now you are wondering what it is going on... well, no panic, it is simple, but more important it is not needed to know it in detail.
The only useful piece of information for you is that between the single quotes `+''` you can use tokens to express part of the date. Here an incomplete, but maybe sufficient list.

| Token  | Description |
| :---:  | :---------: |
|  `%a`  | Locale's abbreviated weekday name (e.g. `Sun`) |
|  `%A`  | Locale's full weekday name (e.g. `Sunday`) |
|  `%d`  | Day of the month (e.g. `01`) |
|  `%b`  | Locale's abbreviated month name (e.g. `Jan`) |
|  `%B`  | Locale's full month name (e.g. `January`) |
|  `%m`  | Month (e.g. `08`) |
|  `%y`  | Last two digits of year (e.g. `18`) |
|  `%Y`  | Full year (e.g. `2018`) |
|  `%W`  | Week number of year, with Monday as first day of week (`00` to `53`) |
|  `%x`  | Locale's date representation (e.g. `23/04/18`) |

Refer to `man date` for more information.
Of course, you are free to combine them with a separator that you wish, e.g. `+'%d/%m/%Y'` or `+'%d %B %Y'`.

Another cool aspect of the command date is that it supports many different values of the option `-d`.
Here a list of examples with the result on the right giving the command on the left on the 19 April 2018.
```Bash
date -d "today" +'%A'                                # Thursday
date -d "tomorrow" +'%d/%m/%Y'                       # 20/04/2018
date -d "Tuesday next week" +'%d %B'                 # 01 May
date -d "next Tuesday +7 days" +'%d %B'              # 01 May
date -d "Thursday next week +7 days" +'%a %d %b %y'  # Thu 03 May 18
```

For the curious reader, here an explanation of the syntax used above in the value specification of the `-p` option.
* The external double quotation mark `" "` are used to specify a string which contains spaces and to be able to get `bash` syntax in it interpreted as such.
* The `$(command)` is the bash command substitution syntax. It means, run `command` and put its output there.
* The rest is simply the usage of the command `date` with the `-d` option and the format specification `+''`.



<a name="no-watermark" />

### Is there a way to delete the watermark from exercise sheets?

Indeed, yes.
It is for us a bit sad that you looked for this answer, though. :cry:
We would appreciate, if you were so kind to let us know why you felt the need to leave out the watermark.
Maybe, it is just about an adjustment we might do for your use case.  
If you really want just not to have the watermark, then run the `Exersice Handler` with the `--doNotPrintWatermark` option.

