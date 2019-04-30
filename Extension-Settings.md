This extension contributes the following settings:

* `git-graph.autoCenterCommitDetailsView`
    * Automatically center the commit details view when it is opened.
    * Default: `true`
    * Type: Boolean
* `git-graph.dateFormat`
    * Specifies the date format to be used in the date column of the graph.
    * Default: `Date & Time`
    * Options:
        * `Date & Time`: Show the date and time, for example "19 Mar 2019 21:34"
        * `Date Only`: Show the date only, for example "19 Mar 2019"
        * `Relative`: Show relative times, for example "5 minutes ago"
* `git-graph.dateType`
    * Specifies the date type to be displayed throughout Git Graph, either the author or commit date.
    * Default: `Author Date`
    * Options:
        * `Author Date`: Use the author date of a commit
        * `Commit Date`: Use the committer date of a commit
* `git-graph.fetchAvatars`
    * Fetch avatars of commit authors and committers. By enabling this setting, you consent to commit author and committer email addresses being sent GitHub, GitLab or Gravatar, depending on the repositories remote origin.
    * Default: `false` (disabled)
    * Type: Boolean
* `git-graph.graphColours`
    * Specifies the colours used on the graph.
    * Default: `["#0085d9", "#d9008f", "#00d90a", "#d98500", "#a300d9", "#ff0000", "#00d9cc", "#e138e8", "#85d900", "#dc5b23", "#6f24d6", "#ffcc00" ]`
    * Type: Array of HEX or RGB colours
* `git-graph.graphStyle`
    * Specifies the style of the graph.
    * Default: `rounded`
    * Options:
        * `rounded`: Use smooth curves when transitioning between branches on the graph
        * `angular`: Use angular lines when transitioning between branches on the graph
* `git-graph.initialLoadCommits`
    * Specifies the number of commits to initially load.
    * Default: `300`
    * Type: Positive Integer
* `git-graph.loadMoreCommits`
    * Specifies the number of commits to load when the "Load More Commits" button is pressed (only shown when more commits are available).
    * Default: `100`
    * Type: Positive Integer
* `git-graph.maxDepthOfRepoSearch`
    * Specifies the maximum depth of subfolders to search when discovering repositories in the workspace.
    * Default: `0` (don't search subfolders)
    * Type: Positive Integer
* `git-graph.showCurrentBranchByDefault`
    * Show the current branch by default when Git Graph is opened. Default: false (show all branches)
    * Default: `false`
    * Type: Boolean
* `git-graph.showStatusBarItem`
    * Show a Status Bar item which opens Git Graph when clicked.
    * Default: `true`
    * Type: Boolean
* `git-graph.showUncommittedChanges`
    * Show uncommitted changes (set to false to decrease load time on large repositories).
    * Default: `true`
    * Type: Boolean
* `git-graph.tabIconColourTheme`
    * Specifies the colour theme of the icon displayed on the Git Graph tab.
    * Default: `colour`
    * Options:
        * `colour`: Show a colour icon which suits most Visual Studio Code colour themes
        * `grey`: Show a grey icon which suits Visual Studio Code colour themes that are predominantly grayscale

This extension consumes the following settings:

* `git.path`
    * Specifies the path of a portable Git installation.
    * Default: not set
    * Type: String - File Path of the Git executable, for example `C:\Program Files\Git\bin\git.exe` on Windows