# unaccent.el

Functions dealing with accented characters, a fork of [unaccent.el from the Emacs Wiki](https://www.emacswiki.org/emacs/download/unaccent.el).

Suggested bindings:

```lisp
(global-set-key [(meta ?\")] 'unaccent-word)
(define-key ctl-x-map [\"] 'unaccent-region)
```

## Doom Emacs Installation

In your file `packages.el`, put this lines :
```lisp
(package! unaccent.el
  :recipe (:host github :repo "pivaldi/unaccent.el"))
```

Don't forget to synchronize the Doom packaging system with the command `doom sync`.

## Note

This package is already loaded by [Pimacs](https://github.com/pivaldi/pimacs "Modular Configuration of Emacs on Top of Doom Emacs").
