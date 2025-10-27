# unaccent.el

Functions dealing with accented characters, a fork of [unaccent.el from the Emacs Wiki](https://www.emacswiki.org/emacs/download/unaccent.el).

Suggested bindings:

```lisp
(global-set-key [(meta ?\")] 'unaccent-word)
(define-key ctl-x-map [\"] 'unaccent-region)
```
