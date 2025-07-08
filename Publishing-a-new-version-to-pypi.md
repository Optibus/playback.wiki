When you want to publish a new version to pypi it needs to be merged to the **main** branch.

locally you need to run bumpversion by doing the following:

`pip install bumpversion`

`git checkout main`

`git pull && bumpversion patch && git push --follow-tags --set-upstream origin main`

This will increase the patch version in `setup.py` (x.y.z -> x.y.z+1) and in `.bumpversion.cfg` 


If you need to update your lock files on your environments using this package (example if using pants)
You may find the zip/tar files with their hash on https://pypi.org/project/playback-studio/0.3.24/#playback-studio-0.3.24.tar.gz (as an example for the 0.3.24 version)