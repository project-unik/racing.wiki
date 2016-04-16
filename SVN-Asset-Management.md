Assets are tracked in an external SVN repository as SVN can handle binary
files much better than Git. The `manage.py` script allows you to easily
integrate the asset repository into your Git workflow.

##### `./manage.py bootstrap`

Bootstraps your repository and checks out the SVN assets. This will install
all the hooks in the `.git-hooks` folder to your local `.git/hooks` folder.
Currently, this is just a `post-checkout` hook that will run `./manage.py
assets-checkout` after a Git checkout.

##### `./manage.py assets-checkout`

This command will checkout the correct SVN revision for the assets. The
SVN revision number is tracked by Git in the `.assets-revision` file

##### `manage.conf`

Configuration file for `manage.py`. Currently looks like this:

```
[assets]
dir = Assets/
revision_file = .assets-revision
svn_url = svn://cloud.niklasrosenstein.com/home/svn/unik-assets.svn
```