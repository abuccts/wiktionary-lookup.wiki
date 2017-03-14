Command Line Usage
==================

An command line executable, `wiktionary`, is provided when the package is installed with `setup.py`.

Usage
-----
```sh
# Install with setup
python setup.py install

# Show human readable information
wiktionary cat

# Output information for all languages
wiktionary --language all cat

# Output machine readable output - suitable for parsing
wiktionary --json cat
```