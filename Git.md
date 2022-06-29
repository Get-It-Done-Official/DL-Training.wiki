# Test your Git knowledge
1. Go to this project: https://github.com/Get-It-Done-Official/DL-Training
2. Click on the fork button which is at the top right of the page, this step will add this training repository under your user-name.
3. Clone the forked repository on your desktop: `https://gitlab.com/<your_user_name>/DL-Training`

## Assignment
1. Go to the `assignments` folder in the repository.
2. Change the python file inside the folder and commit the changes as "update".
3. Add a new python file with any code of your choice and commit the new file as "custom code".
4. Finally, add a summary of the steps you followed to get to this stage and commit the new file as a "summary".
5. Make sure to push the changes to the remote repository.
6. Send the link to your forked project in your batch group.

> **Note**: Make sure you upload python files (.py) for the code assignment and summary as markdown (.md)

### You can refer to the list of basic git commands provided below

# Basic Git Commands
<table>
    <tbody>
        <tr>
            <th>Git task</th>
            <th>Notes</th>
            <th width="400">Git commands</th>
        </tr>
        <tr>
            <td colspan="1">
                <strong>Tell Git who you are</strong>
            </td>
            <td colspan="1">
                Configure the author name and email address to be used with your
                commits.
                <p>Note that Git
                    <a rel="nofollow" class="external-link"
                        href="http://stackoverflow.com/questions/26159274/is-it-possible-to-have-a-trailing-period-in-user-name-in-git/26219423#26219423">
                        strips some characters
                    </a> (for example trailing periods) from <code>user.name</code>.</p>
            </td>
            <td colspan="1">
                <code>git config --global user.name "Sam Smith"</code>
                <p><code>git config&nbsp;--global&nbsp;user.email
                        sam@example.com</code></p>
            </td>
        </tr>
        <tr>
            <td>
                <strong>Create a new local repository</strong>
            </td>
            <td>&nbsp;</td>
            <td>
                <pre>git init</pre>
            </td>
        </tr>
        <tr>
            <td rowspan="2">
                <strong>Check out a repository</strong>
            </td>
            <td>
                Create a working copy of a local repository:
            </td>
            <td>
                <pre>git clone /path/to/repository</pre>
            </td>
        </tr>
        <tr>
            <td>
                For a remote server, use:
            </td>
            <td>
                <pre>git clone username@host:/path/to/repository</pre>
            </td>
        </tr>
        <tr>
            <td><strong>Add files</strong></td>
            <td>Add one or more files to staging (index):</td>
            <td><pre>git add &lt;filename&gt;git add \*</pre></td>
        </tr>
        <tr>
            <td rowspan="2"><strong>Commit</strong></td>
            <td colspan="1">Commit changes to head (but not yet to the remote
                repository):</td>
            <td colspan="1"><pre>git commit -m "Commit message"</pre></td>
        </tr>
        <tr>
            <td colspan="1">Commit any files you've added with <code>git add</code>,
                and also commit any files you've changed since then:</td>
            <td colspan="1"><pre>git commit -a</pre></td>
        </tr>
        <tr>
            <td colspan="1"><strong>Push</strong></td>
            <td colspan="1">Send changes to the master branch of your remote
                repository:</td>
            <td colspan="1"><pre>git push origin master</pre></td>
        </tr>
        <tr>
            <td colspan="1"><strong>Status</strong></td>
            <td colspan="1">List the files you've changed and those you still
                need to add or commit:</td>
            <td colspan="1"><pre>git status</pre></td>
        </tr>
        <tr>
            <td rowspan="2"><strong>Connect to a remote repository</strong></td>
            <td colspan="1">
                If you haven't connected your local repository to a remote
                server, add the server to be able to push to it:
            </td>
            <td colspan="1">
                <code>git remote add origin &lt;server&gt;</code>
            </td>
        </tr>
        <tr>
            <td
                colspan="1">List all currently configured
                remote repositories:</td>
            <td colspan="1"><code>git
                    remote -v</code></td>
        </tr>
        <tr>
            <td rowspan="7"><strong>Branches
                </strong></td>
            <td colspan="1">Create a new
                branch and switch to it:</td><td colspan="1"><pre>git checkout -b &lt;branchname&gt;</pre></td></tr><tr><td
                colspan="1">Switch from one branch to
                another:</td><td colspan="1"><pre>git checkout &lt;branchname&gt;</pre></td></tr><tr><td
                colspan="1">List all the branches in your
                repo, and also tell you what branch you're currently in:</td><td
                colspan="1"><pre>git branch</pre></td></tr><tr><td
                colspan="1">Delete the feature branch:</td><td
                colspan="1"><pre>git branch -d &lt;branchname&gt;</pre></td></tr><tr><td
                colspan="1">Push the branch to your remote
                repository, so others can use it:</td><td colspan="1"><pre>git push origin &lt;branchname&gt;</pre></td>
        </tr>
        <tr>
            <td colspan="1">Push all branches to your
                remote repository:</td>
            <td colspan="1"><pre>git push --all origin</pre></td>
        </tr>
        <tr>
            <td
                colspan="1">Delete a branch on your remote
                repository:
            </td>
            <td colspan="1"><pre>git push origin :&lt;branchname&gt;</pre></td></tr><tr><td
                rowspan="4"><strong>Update
                    from the remote repository</strong></td><td
                colspan="1">Fetch and merge changes on the
                remote server to your working directory:</td><td colspan="1"><code>git
                    pull</code></td></tr><tr><td
                colspan="1">To merge a different branch
                into your active branch:</td><td colspan="1"><pre>git merge &lt;branchname&gt;</pre></td></tr><tr><td
                colspan="1">View all the merge conflicts:<p>View
                    the conflicts against the base file:</p><p>Preview changes,
                    before merging:</p></td><td colspan="1"><code>git diff</code><p><code>git
                        diff
                        --base &lt;filename&gt;</code></p><pre>git diff &lt;sourcebranch&gt; &lt;targetbranch&gt;</pre></td></tr><tr><td
                colspan="1">After you have manually
                resolved any conflicts, you mark the changed file:</td><td
                colspan="1"><pre>git add &lt;filename&gt;</pre></td></tr><tr><td
                rowspan="3"><strong>Tags</strong></td><td
                colspan="1">You can use tagging to mark a
                significant changeset, such as a release:</td><td colspan="1"><pre>git tag 1.0.0 &lt;commitID&gt;</pre></td></tr><tr><td
                colspan="1">CommitId is the leading
                characters of the changeset ID, up to 10, but must be unique.
                Get the ID using:</td><td colspan="1"><pre>git log</pre></td></tr><tr><td
                colspan="1">Push all tags to remote
                repository:</td><td colspan="1"><pre>git push --tags origin</pre></td></tr><tr><td
                rowspan="2"><strong>Undo
                    local changes</strong></td><td colspan="1">If you mess up,
                you can replace the changes
                in your working tree with the last content in head:<p>Changes
                    already added to the index, as well as new files, will be
                    kept.</p></td><td colspan="1"><pre>git checkout -- &lt;filename&gt;</pre></td></tr><tr><td
                colspan="1">Instead, to drop all your local
                changes and commits, fetch the latest history from the server
                and point your local master branch at it, do this:</td>
            <td colspan="1">
                <code>git fetch origin</code>
                <p><code>git reset --hard origin/master</code></p>
            </td>
        </tr>
    </tbody>
</table>