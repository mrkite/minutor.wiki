Minutor Releases were relatively seldom in the past. This is because it is very time consuming
to generate all the binaries for the supported operation systems. We tried to get around this
issue with nightly and inofficial builds, but that generated some confusion wether the project
is still active. So we will now try to make more releases, but maybe not for all OS.

## Automatic Builds
There are "Automatic Builds" which are generated directly on Github. For each Push
or Pull Request automatic CI workflow is triggered for all supported operation systems.
You can find the corresponding Binaries by selecting the [Actions tab](https://github.com/mrkite/minutor/actions)
above and clicking on the most recent successful build.

These versions are dynamically linked. Therefore you may have to install a corresponding
Qt version on your computer. Automatic definition update will also only work when you
provide OpenSSL libraries (Windows).

GitHub will automatically delete these files after 90 days.

## Inoffical Windows Binaries
Here you can find the Windows binary build from the current master branch. It will
not be an automatic build Nightly, but should be updated some days after a new commit.
Sometimes this link also holds the development preview for new features.

[Inofficial Nightly by EtlamGit](https://www.dropbox.com/s/c9n320hjet3hdjf/minutor.zip?dl=0)

This version is not provided by mrkite, but by EtlamGit.
So judge if you trust this or use an external virus scanner after download!

## Inofficial Linux Repository
Here you can find repositories for all major Linux distributions.

[Linux Repositories by Kolcha](https://software.opensuse.org//download.html?project=home%3Anikoneko%3Aminutor&package=minutor)

These are not provided by mrkite or EtlamGit but by user Kolcha.
He is not official part of Minutor project, but has some very good knowledge on CI workflows and modern programming languages.
So judge if you trust this or use an external virus scanner after download!