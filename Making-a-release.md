This is a very rough draft of how to make a release. Most likely generalizable to any repo that follows the `mne-icalabel` structure with docs and versioning.

1. Make new PR that updates version to `0.3` without the `dev0`, adds summary text to the `whats_new.rst` 
2. Build docs manually
3. Upload docs to `gh-pages` branch for new `stable` directory
4. Move `stable` directory to its version e.g. `v0.2` if the new version that is released is `v0.3`.
5. Merge PR
6. Make a release on GH
7. GH-Actions should automatically upload that release to pypi
8. conda-forge recipe should automatically upload new conda-forge recipe
9. Make new PR to modify the `whats_new.rst` and move contents to `whats_new_previous.rst`
10. Modify version to `v0.4dev0` if say previously released version was `v0.3`, and then merge PR

Helpful commands:

`python setup.py sdist bdist_wheel`


`twine upload --repository-url https://test.pypi.org/legacy/ dist/*`

`twine upload dist/*`