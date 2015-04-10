A comparison of Perl 5 and Python 2,3.

The fundamental conclusion (still being debated) is that Perl5 wins based on stability, size of CPAN, and
useful everyday programming features. Python loses due to application-breaking changes in even minor version
changes, fewer modules, and lack of language (syntax especially) features to support common idioms.

Perl6 is a wildcard in this comparison. If Perl6 ships in 2015 (when?) it appears that it will exceed Python
in terms of language features, and it will have the CPAN advantage as well, and most of the original features
of Perl5.

Python pros:

- many powerful language features

- arguably more modern than perl 5

- good library of modules

- pylint

- works with Apache httpd native (via shebang)

- used by smart programmers

Python cons:

- unstable, even small version changes usually break applications, must have several minor/major copies installed and each application needs to know what version it runs under. Even the Python modules are duplicated for each version of Python:

```
py26-cython-0.19.2   C-Extensions for Python
py27-cython-0.19.2   C-Extensions for Python
py32-cython-0.19.2   C-Extensions for Python
```

- no syntax checker, but there is a pylint

- due to unstable aspects, security patches to Python are likely to break the applications

- lack of syntax for some common idioms

- lack of string interpolation

- lack of syntactic sugar for regular expressions

- lack of syntactic sugar for hashes

- whitespace is significant

- smaller number of modules than in CPAN

- functions have to be defined in the file above their call (or presumably pre-defined) which is awkward and like ancient history of C.

- utf support seems awkward

- whitespace not allowed, or simply not Pythonic style? From py-lint:

```
C: 44, 0: No space allowed before bracket
    read_state_data('states_v2.dat', ['order', 'edge', 'choice', 'test', 'func', 'next'] )
```


Perl pros:

- syntactic sugar and DWIM make everyday tasks pleasant, code is expressive but still terse.

- huge library (145,000 modules) in CPAN

- stable, updates to perl won't break applications

- runs under Apache httpd native, via shebang

- available mod_perl for improved performance with Apache httpd (not that we will ever need this).

- good CGI support, and CGI scripts also run unchanged at the command line and don't break pipes or other shell features

- excellent database modules in DBI and DBD

- lexical scoping

- perl -cw syntax checking, as well as Perl::Critic,  B::Lint, and several others (once again CPAN saves the day with a huge number of modules)
