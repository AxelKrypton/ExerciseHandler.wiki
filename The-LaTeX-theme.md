The LaTeX theme is used internally by the `Exercise Handler` and the user does not need to be aware about the commands defined in it.
The only exception regards the `exercise` and the `solution` environments, which have been already described in the [general overview](How-it-works#producing-new-exercises).

However, the LaTeX theme is the only way to customise the layout of the lecture documents and, therefore, it is worth describing it in more detail.
Actually, to provide a new theme, it is crucial to provide a set of commands and environments with a fixed number and type of arguments.
If this is not correctly done, the compilation of the LaTeX files will probably fail.

#### Disclaimer

So far, only one (rather basic) theme was implemented and we did not work so much in the direction of having the best structure ever (for example, thinking to customization).
Therefore, you have to deal with the restrictions described in the following.
However, if you would like contribute or if you wish us to release some restrictions, feel free to open an Issue and/or to contact us.


## The packages in the theme

At the moment, as you can read below, we use multiple optional command arguments.
Since LaTeX/TeX does not support this feature, an external package needs to be used.
In the default provided theme, [`xargs`](https://ctan.org/pkg/xargs?lang=en) is loaded, but you are free to use an alternative one for your custom theme.

The other packages, which are used in the default provided theme and which could be useful in general in a customised theme, are [`babel`](https://ctan.org/pkg/babel) and [`etoolbox`](https://ctan.org/pkg/etoolbox).
The use of the former is encouraged, since it allows the user to choose the language in the `TexLocaldefs.tex` file passing an option to it.
The latter provides a series of functionality, which may facilitate the work in writing the theme.

An indirect package that can be also used in the theme implementation, but that is loaded in the `TexLocaldefs.tex` file, is the [`arrayjobx`](https://ctan.org/pkg/arrayjobx) one.
It is handy to handle tutor names and emails.

## The commands in the theme

If you want to set up a theme from scratch, you need to provide few commands with a given format.
To better introduce them, we provide the way they are called (which makes explicit how many arguments and of which type are needed), together with a short description.
Optional arguments are filled with their default value.

* `\Heading[true]`  
This command is responsible for typesetting the header of any sheet.
The optional argument is a boolean value (either `true` or `false`) which triggers the printing of the tutor name(s) and email(s) provided by the user in the `TexLocaldefs.tex` file.
Only in the exam such a list is not printed (optional argument set to `false`).
The macros `\lecture`, `\professor` and `\semester` as well as the arrays `\Tutor` and `\TutorMail` defined in the `TexLocaldefs.tex` file are meant to be used here.

* `\Sheet{}[][]`  
This command is used to add a title to the pdf.
The first, mandatory argument identifies the type of sheet.
Possible values are `exercise-sheet`, `solution-sheet`, `exam`, `exam-solution` or `presence-sheet` and string comparison allows to customise individually different sheets.
The second argument contains the number of the sheet and it is always passed, except for the exam.
The last argument is the string specified via the option `-p` and is used only for exercise sheets.
The macro `\exerciseSheetSubtitlePrefix` defined in the `TexLocaldefs.tex` file is meant to be used here.

* `\ExamCoverPage{}{}`  
This command needs the number of exercises in the exam as first argument and a comma-separated list of scores as second argument.
The `Exercise Handler` deduces them from the exercise files for the exam (read about the arguments of the `exercise` environment further below).
The macros `\examDuration`, `\examDate`, `\examRules`, `\makeBinaryExam` and `\myEveryEvenRowColor` defined in the `TexLocaldefs.tex` file are meant to be used here.

* `\PresenceSheet{}{}{}{}{}`  
This command automatically builds the table for the presence sheet.
The five arguments contain, respectively, a comma-separated list of exercise numbers (e.g. `,1,2.1,2.2`), a comma-separated list of exercise strings (e.g. `,Ex1,Ex2.1,Ex2.2`), the number of exercises in the sheet, the number of students in the tutorial and a comma-separated list of students name.
The macros `\myEveryEvenRowColor`, `\hideSignatureColumnInPresenceSheet` and `\hideExercisesColumnInPresenceSheet` defined in the `TexLocaldefs.tex` file are meant to be used here.

* `\begin{exercise}[][] \end{exercise}`  
The exercise environment has two optional arguments to specify, respectively, a title and a score for the exercise.
The latter should be just a number and any decoration (e.g. the word *points*) should be added in the theme.
The theme should contain a counter, which is used and incremented in this environment.  
<sub>**Note:** In versions `> 1.0` the score for the exam can be also in the format `2+7+11=20`, instead of a simple integer. </sub>

* `\begin{solution}[][] \end{solution}`  
The `solution` environment is completely analogous to the `exercise` one.  
<sub>**Note:** The second optional parameter of the `solution` environment is available in versions `> 1.0`. </sub>

## Traslations in the theme

If you are going to edit an existing theme or to write a new one, there is another feature you should be aware of.
Any word should not be printed in the pdf in a given, hard-coded way, because it would clearly break the support for different languages.
Even though this is not an obligation and you could decide to write your own theme in a precise language, it is extremely easy to achieve multiple languages support.
In the `Vocabulary.tex` file, which is always internally used by the `Exercise Handler`, the `\translate{}` command has been implemented as interface with the vocabulary.
It suffices to use them with a key in order to obtain a translation in the language in use (which will be set by the user in the set-up).
A second `\Translate{}` command does also the translation, but it capitalises the first letter.

## Send us your theme!

If you put some effort in implementing your own theme, we would be glad to include it in the repository mentioning you as contributor.
Feel free to contact us.
