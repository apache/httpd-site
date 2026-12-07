Title: Git Workflow
license: https://www.apache.org/licenses/LICENSE-2.0

# Git Workflow

The Apache HTTP Server documentation lives in the same Git repository
as the server source code, at
[github.com/apache/httpd](https://github.com/apache/httpd). This page
walks you through checking out the docs, setting up the build tools,
and submitting your changes.

If you're new to Git, don't worry — the commands below are all you need
to get started.

## Which Path Is Yours?

There are two ways to get a change in, depending on whether you are a
committer on the project.

- **Not a committer?** Welcome. Fork the repository, work on a branch,
  and open a pull request. A committer will review and merge it. See
  [Non-Committers: Fork, Branch, and Pull Request](#non-committers).
- **A committer?** You don't need a fork, a branch, or a pull request.
  The httpd project works by *Commit Then Review* (CTR): commit
  directly to the branch, and others review after the fact. See
  [Committers: Commit Then Review](#committers).

Both paths start with the same checkout and build tools, described
next.

## Checking Out the Repository

There are two active branches:

- **trunk** — the development branch (next release)
- **2.4.x** — the current stable release

We recommend a separate working tree for each branch. First, clone the
repository as `httpd-trunk`:

    git clone https://github.com/apache/httpd.git httpd-trunk

Then make a second clone called `httpd-2.4` and switch it to the 2.4.x
branch:

    git clone https://github.com/apache/httpd.git httpd-2.4
    cd httpd-2.4
    git checkout 2.4.x

Having both lets you work against either branch. Most documentation
changes should target **trunk** first, then be backported to 2.4.x if
applicable.

Committers: clone the same URL and push to it directly. Make sure your
GitHub account is linked to your ASF account (see
[gitbox.apache.org](https://gitbox.apache.org/setup/)), or your push
will be refused.

## Getting the Build Tools {#build-tools}

The documentation build tools are kept separately, in Subversion. In
**each** of your two trees, check them out into `docs/manual/build`:

    cd httpd-trunk/docs/manual
    svn co https://svn.apache.org/repos/asf/httpd/docs-build/trunk build

    cd httpd-2.4/docs/manual
    svn co https://svn.apache.org/repos/asf/httpd/docs-build/trunk build

See [Documentation Format and Build](docsformat.html) for the
source layout and how to use the tools.

## Non-Committers: Fork, Branch, and Pull Request {#non-committers}

If you are not a committer, submit changes as pull requests against
[github.com/apache/httpd](https://github.com/apache/httpd). A committer
will review your pull request and merge it, or ask for revisions.

### 1. Fork the Repository

On GitHub, fork [apache/httpd](https://github.com/apache/httpd) to your
own account, then add your fork as a remote in your checkout:

    git remote add fork https://github.com/YOUR-USERNAME/httpd.git

### 2. Update Your Checkout and Create a Branch

Always pull the latest changes before you start editing, then create a
branch for your work:

    git pull
    git checkout -b fix-proxy-example

### 3. Edit the Documentation

Documentation files are in the `docs/manual/` subdirectory. Find the
file you want to change, make your edits, and save.

### 4. Commit and Push

    git add docs/manual/mod/mod_rewrite.xml
    git commit -m "mod_rewrite: clarify RewriteRule flags example"
    git push fork fix-proxy-example

### 5. Open the Pull Request

Open a pull request against
[apache/httpd](https://github.com/apache/httpd). After you push, GitHub
shows a "Compare & pull request" button on your fork's page; click it.

At the top of the pull request form are two dropdowns: **base** (the
branch your change goes *into*) and **compare** (your branch). Set
**base** to:

- **`trunk`** — for most changes. This is the default.
- **`2.4.x`** — if your change only applies to the 2.4 release.

In the description, include:

- A brief description of what you changed and why
- Whether it should also be backported to 2.4.x
- A reference to the Bugzilla ticket, if there is one

### Sending a Pull Request to the 2.4.x Branch

If your change is only for 2.4.x, do the work in your `httpd-2.4` tree,
which already has the `2.4.x` branch checked out. Create your branch
from there, so it starts from 2.4.x rather than trunk:

    cd httpd-2.4
    git checkout 2.4.x
    git pull
    git checkout -b fix-2.4-proxy-example

Edit, commit, and push as above:

    git push fork fix-2.4-proxy-example

When you open the pull request, change the **base** dropdown from
`trunk` to **`2.4.x`**. Check the list of commits and files GitHub
shows you: it should contain only your change. If it shows hundreds of
unrelated commits, the base is set to the wrong branch.

You can also go straight to a pull request form with the right base
using a URL like this (replace `YOUR-USERNAME` and the branch name):

    https://github.com/apache/httpd/compare/2.4.x...YOUR-USERNAME:fix-2.4-proxy-example

If you use the [GitHub CLI](https://cli.github.com/), pass the base
branch with `--base`:

    gh pr create --repo apache/httpd --base 2.4.x

## Committers: Commit Then Review {#committers}

Committers work under *Commit Then Review* (CTR). You don't fork, and
you don't need a branch or a pull request for ordinary documentation
changes. Commit to the branch and push. Others on the project review
your change afterward, on the
[commits mailing list](https://httpd.apache.org/lists.html), and will
tell you if something needs fixing.

### 1. Update and Edit

Work in your `httpd-trunk` clone. Pull first, then edit the `.xml`
source files under `docs/manual/`:

    cd httpd-trunk
    git pull

### 2. Validate

[Build and validate](docsformat.html#validation) before you commit.
Don't commit generated files; see [What's Auto-Generated?](docsformat.html#autogenerated).

### 3. Commit and Push

    git add docs/manual/mod/mod_rewrite.xml
    git commit -m "mod_rewrite: clarify RewriteRule flags example"
    git push origin trunk

If the push is rejected because someone else pushed first, run
`git pull --rebase` and push again.

### When to Use a Pull Request Anyway

CTR is the default, not a rule. Open a pull request, from a branch on
the main repository or from your fork, when you want feedback *before*
the change lands. Good cases are a large rewrite, a restructuring of
several pages, or a change you aren't sure is right. Follow the
non-committer steps above.

If a change is controversial, raise it on
[dev@httpd.apache.org](https://httpd.apache.org/lists.html) rather than
committing it.

### Committing to 2.4.x

For a change that applies only to 2.4, commit in your `httpd-2.4`
tree, which has `2.4.x` checked out, and push to `origin 2.4.x`. For a
change that is also in trunk, backport it as described next.

## Backporting a Change to 2.4.x (for Committers) {#backporting}

Most documentation changes land on **trunk** first. If a trunk change
also applies to 2.4, a committer brings it over to the `2.4.x` branch
with `git cherry-pick`, which copies a commit from one branch onto
another.

### 1. Find the Commit

After the change is on trunk, note the commit hash. For a merged pull
request, you can find it on the pull request page (the "merged commit"
link). Otherwise, look in your trunk tree:

    cd httpd-trunk
    git pull
    git log --oneline -- docs/manual/mod/mod_rewrite.xml

If the pull request was merged as several commits rather than squashed
into one, note each of them, oldest first.

### 2. Cherry-Pick It onto 2.4.x

In your `httpd-2.4` tree, fetch the latest trunk commits and
cherry-pick:

    cd httpd-2.4
    git checkout 2.4.x
    git pull
    git fetch origin trunk
    git cherry-pick -x abc1234

The `-x` option adds a "(cherry picked from commit abc1234)" line to
the commit message, so anyone can trace the backport to the original
trunk change. For several commits, list them in order:
`git cherry-pick -x abc1234 def5678`.

### 3. Resolve Conflicts, If Any

The 2.4 version of a file may differ from trunk, for example where a
section documents a feature that only exists in trunk. If the
cherry-pick stops with a conflict, edit the affected files to keep
what's right for 2.4, then:

    git add docs/manual/mod/mod_rewrite.xml
    git cherry-pick --continue

To give up and start over, run `git cherry-pick --abort`.

### 4. Validate and Push

[Build and validate](docsformat.html#validation) the 2.4 docs, then
push:

    git push origin 2.4.x

If you'd rather have the backport reviewed first, push the result to a
branch on your fork and open a pull request with **base** set to
`2.4.x` instead, as described above.

## Tips

- **Name your branches descriptively** — `fix-proxy-example` is more
  helpful than `patch-1`.
- **Keep changes focused** — one logical change per pull request (or
  per commit, for committers) is easier to review.
- **Check your XML** — [validate](docsformat.html#validation) before
  submitting.

## See Also

- [Documentation Format and Build](docsformat.html) — how to validate
  and build the docs locally
- [Style Guide](style-guide.html) — markup and prose conventions
- [Tools for Contributors](tools.html) — recommended editors and
  utilities
