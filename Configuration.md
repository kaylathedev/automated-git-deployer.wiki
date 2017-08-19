Open the file at `config/config.json`.

This file is read by the PHP scripts to find out what repositories you have, and how it should update them.

## Descriptions

* `"home"`
    - This tells the PHP script where the user's home directory is.

* `"web-access-key"`
    - The code that is used to allow external HTTP requests. For example, if someone makes a request to `http://yourdomain.com/deploy?passcode=s0MEtH1nG`, the script will check if their pass-code is the same as ours.

* `"repos"`
    - A list of repositories that can be updated.

* `"known-hosts"`
    - A list of hostnames and their keys. This is in the same format as the [`.ssh/known_hosts`](http://en.wikibooks.org/wiki/OpenSSH/Client_Configuration_Files#.7E.2F.ssh.2Fknown_hosts) file.

* `"private-key"`
    - If required, this will be used to make the pull requests in the git repositories. If you don't use a key, then ignore this field.

## Repositories

When you make a new repository, you must also add the entry under the `"repo" section.

* `"name"`
    A name for this entry. It doesn't matter what it is, just pick one.

* `"id"`
    The organization name + the repo name. So if your repository is at http://bitbucket.org/testcompany/project1, then the id must be `"testcompany/project1"`

* `"branch"`
    The script will pull the code from this branch. If you don't know, then type `"master"`.

* `"location"`
    This is where the scripts will put the repository. If you want your project at /srv/www/project1, then put `"/srv/www/project"`.

* `"remote"`
    The URL that the scripts will pull from. Keep in mind, the scripts are "pull"ing from your git repository. If your git repository is hosted online (e.g. BitBucket, GitHub), then the scripts will pull from there.

* `"hooks"` (optional)
    You can put your commands here to be ran every time something happens.
    * `"post-update"`
        Put your commands in `"post-update"` if you want them to be ran after the scripts update your repositories.
