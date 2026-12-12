# NAME

alpm-package-changelog – a text file used as changelog for ALPM based packages.

# DESCRIPTION

An optional changelog file, that describes changes to a package.

Such files are located at the root of ALPM packages and are named **.CHANGELOG**.

## General Format

An **alpm-package-changelog** is a newline terminated text file with no specific format.

# EXAMPLES

The **alpm-package-changelog** file is specified in the **PKGBUILD** of a package:

```text
changelog=example.changelog
```

The **makepkg** package build tool then stores it as **.CHANGELOG** in the resulting **alpm-package** file.

As no specific format is enforced, the below is a non-exhaustive list of possible format examples.

## Version based changelog

```text
0.1.0-2: Rebuild against library libexample version 2.0.0.
0.1.0-1: Add initial package.
```

## Date and author based changelog

```text
2026-02-01 John Doe <john@example.org>
  * example 0.1.0-2 Rebuild against library libexample version 2.0.0.

2026-01-01 John Doe <john@example.org>
  * example 0.1.0-1 Add initial package.
```

# SEE ALSO

**PKGBUILD**(5), **SRCINFO**(5), **alpm-package**(7), **makepkg**(8), **pacman**(8)
