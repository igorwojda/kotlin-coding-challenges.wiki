This repository contains [Android Studio](https://developer.android.com/studio/) project. We can quickly open the project simply by checking out this the project from a git repository.

1. Install [Android Studio](https://developer.android.com/studio/) (we need version 3.3+ because of a [bug](https://youtrack.jetbrains.com/issue/KT-28090) in previous versions that reruns tests incorrectly)
2. Install git `brew install git` using cmd
3. Import project by using Android Studio menu: `File -> New -> Project From Version Control -> Git`
4. Enter Repository URL `https://github.com/igorwojda/kotlin-coding-puzzle.git`  and click `clone`
5. Navigate to [app/src/test/java/com/igorwojda](/app/src/test/java/com/igorwojda/) folder in `Project` view or
   [app/java/com (test)/igorwojda](/app/src/test/java/com/igorwojda/) in `Tests`/`Android` view in project panel.
6. Optionally install [Markdown Navigator](https://plugins.jetbrains.com/plugin/7896-markdown-navigator) plugin for Android Studio to have
   nice preview of markdown files containing puzzles description.

> If you can't run tests after opening the project please restart Android Studio.