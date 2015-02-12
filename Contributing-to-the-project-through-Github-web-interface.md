If you are confident using `git` from the command line of your computer, please do that. If not, then follow this guide to contribute to the project through Github's web interface.

### <a name="scope_of_work">Identify your scope of work.</a>

This should be a small set of work, such as modifying the xsl stylesheet to map a specific PBCore xml element to its EBU RDF-XML counterpart.

### <a name="create_branch">Create a branch</a>

1. From project home page, https://github.com/WGBH/pbucore, locate the drop down that lists the branches, and make sure you are on the `master` branch.

  ![image](https://cloud.githubusercontent.com/assets/1507490/6155071/36df13a4-b1e5-11e4-80be-7edf8900bfcc.png)

1. Click the box, and type in a meaningful name for your new branch. Then click "Create branch".

> __IMPORTANT!__ Make sure you are creating your branch `from 'master'`!

  ![image](https://cloud.githubusercontent.com/assets/1507490/6155357/80b9f744-b1e7-11e4-93f2-ee3e677b5ee2.png)

### <a name="copy_file">Copy the file to your computer for editing.</a>
1. Awesome! You have a branch. Now you can copy the file from Github to your computer, and make some changes. Navigate to a file you want to change, e.g. `pbcore-2-ebucore.xsl`.

  ![image](https://cloud.githubusercontent.com/assets/1507490/6157363/91dbb3d8-b1f5-11e4-9eff-f8cc21fe6033.png)

1. Click the file to view it. Notice that you are still on the branch you created in [Create a branch](#create-a-branch). Here you can copy and paste the file to your computer, and make edits.

> __HINT:__ The "Raw" button (toward the left of the screen) will display a view of the file that may be easier to copy.

  ![image](https://cloud.githubusercontent.com/assets/1507490/6157558/321dabc0-b1f7-11e4-8be2-2a2f0afb1e4c.png)

### <a name="commit_files">Commit your changed file to your branch on Github.</a>
1. After you are satisfied with the changes you made to your file on your computer, you are ready to commit it to __*your branch*__ in the Github repository. From the screen in [Copy the file to your computer for editing](#copy_file), click on the "Edit" icon (with the pencil, toward the left of the screen).

  ![image](https://cloud.githubusercontent.com/assets/1507490/6158148/ab64c036-b1fc-11e4-874b-34abc392831b.png)


1. Here you are presented with the Github editor. Copy and paste the file from your computer into the editor.

  ![image](https://cloud.githubusercontent.com/assets/1507490/6159043/7161ff76-b205-11e4-8de6-b22782e64ae2.png)


1. When you are ready to commit your change, scroll to the bottom of the editor. Enter a meaningful commit message. Make sure the `Commit directly to [your branch]` option is selected. Click "Commit changes".

  ![image](https://cloud.githubusercontent.com/assets/1507490/6159058/bb1e86e8-b205-11e4-971c-67b9a75dbccb.png)

### <a name="add_files">Add new files to your branch on Github.</a>

1. If you need to add new files, go back to the project home page. Make sure you are on your branch, then click the `+` button after `pbucore / `.

![image](https://cloud.githubusercontent.com/assets/1507490/6159140/819fae96-b206-11e4-9fd7-2259d3677a5d.png)

1. Give your file an appropriate name, use the editor to write (or paste) your file.

![image](https://cloud.githubusercontent.com/assets/1507490/6159161/de396dae-b206-11e4-90f9-7aa5643af3d6.png)

1. At the bottom of the screen, commit your file in the same way as you did in [Commit your changed file to your branch on Github.](#commit-your-changed-file-to-your-branch-on-github).


### <a name="create_pr">Create a pull request (PR) for your branch.</a>
1. After adding/editing all the files you need to, go back to the project home page. You may see a bar labeled "Your recently pushed branches" that contains your branch name. If you are ready to merge your branch into the `master` branch, click the "Compare & pull request" button.

  ![image](https://cloud.githubusercontent.com/assets/1507490/6159228/8fd33018-b207-11e4-943a-701eada1f70a.png)


1. Enter a meaningful message that briefly describes your branch as a whole. Then click "Create pull request".

  ![image](https://cloud.githubusercontent.com/assets/1507490/6159239/bcfacc4a-b207-11e4-8d9d-83e53fb52096.png)

  > __NOTE:__ If you do not see the "Able to merge" green checkbox, then you may need to rebase your branch onto the `master` branch. Leave a comment for `@afred` in the comments.

### <a name="wait_for_merge">Wait for merge, or fix anything that needs to be fixed.</a>

1. Congrats! We now have a PR for your branch that can be reviewed by others, and hopefully merged into the `master` branch.

  ![image](https://cloud.githubusercontent.com/assets/1507490/6159270/11b5866c-b208-11e4-94e6-60e2a9371f6e.png)

  If there is any additional conversation that needs to happen before merging your PR, it should happen in the comments section below.

  ![image](https://cloud.githubusercontent.com/assets/1507490/6159311/98863f38-b208-11e4-9ad5-97c60d78954d.png)

1. If additional changes need to be made to your PR before merging, simply make your changes as you did in the previous steps, making sure to do so __*on your branch*__. The PR will automatically update after any new commits to your branch. Once you've fixed what needs fixing, notify someone in the comments section of the PR by mentioning their github username with the `@` symbol.