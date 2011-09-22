## How to Submit a Bug Report

If you encounter an error while working with Parrot and don't understand what is causing it, create a bug report using the `parrotbug` utility. In the Parrot root directory, run:

    $ ./parrotbug

and follow the prompts.

If you just want to use email to create the bug report, send an email to tickets@parrot.org.

If you know how to fix the problem you encountered, then think about submitting a patch, or getting commit privileges (explained below).

## A Note on Random Failures

If you encounter errors that appear intermittently, it may be difficult for Parrot developers to diagnose and solve the problem. Therefore, it is necessary to control the sources of "randomness" in Parrot in order to eliminate the unpredictable nature of the bug. Generally, there are three common areas that should be considered:

* Pseudo-Random Number Generator
  * Direct use of a *pseudo-random number generator* (PRNG) from within Parrot programs will lead to inconsistent results. If possible, isolate the bug from PRNG use, for example, by logging the random values which trigger the error and then hard coding them.

* Address Space Layout Randomization
  * Several operating systems provide a security measure known as *Address Space Layout Randomization* (ASLR). In bugs involving stray pointers, this can cause corruption in random Parrot subsystems. Temporarily disabling this feature may make this problem consistent and therefore debuggable. If you are running a GNU/Linux system, you can disable ASLR by setting `/proc/sys/kernel/randomize_va_space` to 0.

* Hash Seed
  * Parrot's hash implementation uses randomization of its seed as a precaution against attacks based on hash collisions. The seed used can be directly controlled using Parrot's `--hash-seed` switch. To determine what seeds are causing the error, Parrot can be rebuilt with `$DEBUG_HASH_SEED` set to 1 which will cause Parrot to output the hash seed being used on every invocation.

## How to Create a Patch

Try to keep your patches specific to a single change and verify that your change does not break any tests by running `make test`. If there is no test for the fixed bug, please provide one.

In the following examples, `parrot/` contains the Parrot distribution, and `workingdir/` contains `parrot/`. The name `workingdir/` is just a placeholder for whatever the distribution's parent directory is named on your system.

    workingdir
        |
        +--> parrot
                |
                +--> LICENSE
                |
                +--> src
                |
                +--> tools
                |
                +--> ...

### Using Git

If you are working with a clone of the Parrot repository, then please generate your patch via `git diff`:

    $ cd parrot
    $ git diff > my_contribution.patch

### Single diff

If you are working from a released distribution of Parrot and the change you wish to make affects only one or two files, then you can supply a diff for each file. The diff should be created in `parrot/`. Make sure to create a unified diff, with diff -u.

    $ cd parrot
    $ diff -u docs/submissions.pod docs/submissions.new > submissions.patch

Windows users will probably need to specify the `-ub` switches.

### Recursive diff

If the change is more wide-ranging, then create an identical copy of Parrot in `workingdir/` and rename it `parrot.new`. Modify `parrot.new` and run a recursive diff on the two directories to create your patch. The diff should be created in `workingdir/`.

    $ cd workingdir
    $ diff -ur --exclude='.git' parrot parrot.new > docs.patch

Mac OS X users should also specify the `--exclude=.DS_Store` switch.

### CREDITS

Each and every patch is an important contribution to Parrot and it's important that these efforts are recognized. To that end, the `CREDITS` file contains an informal list of contributors and their contributions to Parrot. Patch submitters are encouraged to include a new or updated entry for themselves in `CREDITS` as part of their patch. The format for entries in `CREDITS` is defined at the top of the file.

## How to Submit a Patch

1. Login to Parrot's [issue tracking system](https://trac.parrot.org/parrot) or create an account if you don't already have one.

2. If a ticket already exists for the bug or feature that your patch relates to, just attach the patch directly to the ticket. Otherwise, select *New Ticket* at the top of the page.

3. The *Summary* textbox should contain a clear and concise summary of the issue. You do not need to prefix the summary with a `[PATCH]` identifier. Instead, in the lower-right corner of the new ticket page, select *new* in the *Patch status* drop-down box.

4. The *Description* textbox should explain the purpose of the patch and a list of all files affected with a summary of the changes made in each file. Optionally, the output of the `diffstat` utility when run on your patch(es) may be included at the bottom of the message body.

5. Set the *Type* of the ticket to *patch*. Set other relevant drop-down menus, such as *Version* (the version of Parrot where you encountered the problem), *Platform*, or *Severity*. As mentioned above, select *new* in the *Patch status* drop-down box.

6. Check the box for *I have files to attach to this ticket*. Double-check that you've actually done this because it's easy to forget. **DO NOT** paste the patch file content into the *Description* textbox.

7. Click the *Create ticket* button and attach your patch file(s) on the next page.

## Applying Patches

You may wish to apply a patch submitted by someone else before the patch is incorporated into the repository.

For single diff patches or Git patches, copy the patch file to `parrot/` and run:

    $ cd parrot
    $ git apply new_changes.patch

For recursive diff patches, copy the patch file to `workingdir/` and run:

    $ cd workingdir
    $ git apply new_changes.patch

To be on the safe side, run `make test` before actually committing the changes.

## Configuration of Files to Ignore

Sometimes new files will be created during the configuration and build process of Parrot. These files should not show up in the output of the following commands:

    $ git status

or:

    $ perl tools/dev/manicheck.pl

In order to keep the two different checks synchronized, the `MANIFEST` and `MANIFEST.SKIP` files should be regenerated with:

    $ perl tools/dev/mk_manifest_and_skip.pl

## How to Submit Something New

1. Add your new file path(s) - relative to `parrot/` - to the `MANIFEST` file. Create a patch for the `MANIFEST` file according to the instructions in *How to Submit a Patch*.

2. If you have a new test script ending in `.t`, some mailers may become confused and consider it an `application/x-troff` file. If you're using a GNU/Linux system, you can avoid this by using `diff -u /dev/null newfile.t > newfile.patch`

3. Login to Parrot's [issue tracking system](https://trac.parrot.org/parrot) or create an account if you don't already have one.

4. Select *New Ticket* at the top of the page.

5. The *Description* textbox should explain the purpose of the patch and a list of all files affected with a summary of the changes made in each file. Optionally, the output of the `diffstat` utility when run on your patch(es) may be included at the bottom of the message body.

6. Set the *Type* of the ticket to *patch*. Set other relevant drop-down menus, such as *Version* (the version of Parrot where you encountered the problem), *Platform*, or *Severity*. As mentioned above, select *new* in the *Patch status* drop-down box.

7. Check the box for *I have files to attach to this ticket*. Double-check that you've actually done this because it's easy to forget. **DO NOT** paste the patch file content into the *Description* textbox.

8. Click the *Create ticket* button and attach your patch file(s) for `MANIFEST` and any new file(s) on the next page.

## What Happens Next?

If you created a new ticket for the submission, you will be taken to the page for the new ticket and can check on the progress of your submission there. This identifier should be used in all correspondence concerning the submission.

Everyone on Trac sees the submission and can comment on it. A developer with commit privileges can push it to the repository once it is clear that it is the right thing to do.

However, developers with commit privileges may not commit your changes immediately if they are large or complex as peer review may take some time.

A list of active tickets can be found at http://trac.parrot.org/parrot/report/1

A list of all the unresolved patches is at http://trac.parrot.org/parrot/report/15

## Patches for the Parrot Website

Parrot's [website](http://parrot.org) is managed with Drupal. Submit changes through the usual ticket interface in Trac.

## Getting Commit Privileges

If you are interested in getting commit privileges, several steps must be taken:

1. Submit several high quality patches (and have them committed) via the process described above. This may take weeks or months.

2. Obtain a Trac account at http://trac.parrot.org/parrot

3. Submit a [Parrot Contributor License Agreement](http://www.parrot.org/files/parrot_cla.pdf). This document signifies that you have the authority to license your work to the Parrot Foundation for inclusion in their projects. You may need to discuss this with your employer if you contribute to Parrot on work time or using work resources depending on your employment agreement.

4. Request commit access via the [parrot-dev](http://lists.parrot.org/mailman/listinfo/parrot-dev) mailing list, or via IRC (`#parrot` on irc.parrot.org). The existing committers will discuss your request in the next couple of weeks.

5. If approved, a metacommitter will update the permissions to allow you to commit to Parrot (see the `RESPONSIBLE_PARTIES` file for the current list). Welcome aboard!