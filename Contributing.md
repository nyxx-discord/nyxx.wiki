## Setting up environment
 1. Create fork
 2. Clone repo <br>
   ```bash
   $ git clone https://github.com/ExampleName/Nyxx.git
   Cloning into 'Nyxx'...
   remote: Counting objects: 15377, done.
   remote: Total 15377 (delta 0), reused 0 (delta 0), pack-reused 15377
   Receiving objects: 100% (15377/15377), 21.64 MiB | 2.36 MiB/s, done.
   Resolving deltas: 100% (8584/8584), done.
   Checking connectivity... done.
   ```
   >*Replace `ExampleName` with Github username*
 3. Move to your cloned repo
 4. Create new branch which describes your work
   ```bash
   $ git checkout featurenName
   ```
## Making changes

Depending on your changes there are certain rules to follow:
1. Adding new feature
   * Your changes should be fully documented in code
   * Make sure `dartfmt` don't report any error.
   * Make sure `dartanalyzer` don't return any errors <br>
     *Note: It's fine if output returns warnings or lints*
   * Keep your code consistent.
2. Making a commit.
   * Don't include many chnages in just one commit 
   * Write proper documentation on what are you doing
3. Making pull request
   * Pull request should have short description what are you done
   * Make pull request to `development` branch
