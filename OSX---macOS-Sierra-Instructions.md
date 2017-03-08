# Installing Java6 on OSX

1. Install [homebrew](https://brew.sh/)
2. Install caskroom versions: `brew tap caskroom/versions` (see: [homebrew-versions](https://github.com/caskroom/homebrew-versions))
3. Install java6: `brew cask install java6`

__Now you *should* be able to run OpenElectribeEditor on newer versions of OSX__

#### NOTES

- If you are still seeing an **"unable to open companion shared library"** error, try **right-clicking** -> **"show package contents"**, then running the program from there.